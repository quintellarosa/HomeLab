# HomeLab Ansible Repository — Agent Guidelines

This repository automates a personal HomeLab workstation (**Dell Precision 7550** — Intel Xeon W-10855M, 12 vCPUs, 61 GiB RAM, 3 NVMe SSDs, running Ubuntu 26.04.1 LTS), unattended OS ISO baking, and KVM-hosted infrastructure including a **Windows Server 2025 Domain Controller** (`DomainController`).

---

## Hard Constraints & Architectural Rules

1. **NEVER modify `roles/DBManagers/PostgreSQL/` without asking the user first.**
   - `roles/DBManagers/PostgreSQL/` must remain 100% generic (base PostgreSQL install, dynamic bridge/NIC discovery from `bind_to_interface` / `create_networks` / `attached_networks` / `default_ipv4`, systemd drop-in `wait-libvirt-nic.conf`).
   - All application-specific PostgreSQL tasks (roles, databases, extensions, `pg_hba.conf` pod CIDR rules, firewall rules, `ALTER SYSTEM` tuning) MUST live inside the respective application role (`AWX`, `GitLabCEOmnibus`, `Keycloak`, `Backstage`, `RomM`, etc.).
2. **Inventory variables always prevail over role defaults (`deploys:` & object-like config).**
   - All Kubernetes cluster workloads are declared under each cluster's `deploys:` dictionary in `inventory.yml` and dispatched dynamically by `roles/Kubernetes/Deploys/`.
   - Each application role defines object-like defaults (`<app>_deploy_defaults`) recursively merged with `deploys.<App>` (`combine(..., recursive=True)`) so inventory values (`postgresql.host`, `postgresql.port`, `library.host_path`, etc.) always override role defaults.
   - Never assume applications share a single PostgreSQL server; every role works against either local or remote PostgreSQL.
3. **Single encrypted Ansible Vault file (`vault/vault.yml`, gitignored).**
   - All local CLI secrets live in `vault/vault.yml` (gitignored so it is never pushed to public GitHub, loaded conditionally via `include_vars` in playbook `pre_tasks` when present, and supplied via AWX Custom Credential / Extra Vars or a private GitLab mirror in AWX) and must be documented with placeholder values in `vault/vaultExample.yml`.
   - Do **not** introduce `group_vars/` or `host_vars/` directories for secrets.
4. **Cross-distro Linux roles (`ansible.builtin.*` only).**
   - All Linux roles must support `Debian`, `RedHat`, and `Suse` OS families and use **only** `ansible.builtin.*` modules (no external Galaxy collection dependencies on Linux workstation roles).
   - Windows Server roles (`ActiveDirectoryDomainServices`, `DNS`, `DHCP`) may use `ansible.windows`, `community.windows`, and `microsoft.ad`.
5. **No hardcoded `virbr0`, `default`, or subnet assumptions.**
   - Derive domains from `all.vars.domains` (`internal` / `external`), networks/subnets/DNS/ranges from `all.vars.networks.<name>` (`lab01`, `lab02`), hypervisor bridge creation from `create_networks`, K8s interface binding from `bind_to_interface` / `attached_networks`, and VM NIC bindings from `nics`.
6. **Clean Kubernetes deployments.**
   - Set `revisionHistoryLimit: 2` on custom Deployments so old ReplicaSets don't accumulate.
   - Expose web UIs over trusted HTTPS via Cilium Ingress (`ingressClassName: cilium`) + `cert-manager` (`cert-manager.io/cluster-issuer: homelab-ca`) and mount `/etc/kubernetes/homelab-root-ca.crt` into pods that make outbound HTTPS calls inside the HomeLab.

---

## Repository Structure

### Inventory (`inventory.yml`)
- `all.vars.domains`: `internal: "quintellarosa.home"`, `external: "quintellarosa.com"`. Each K8s app under `deploys:` (and `pgadmin.kubernetes`) includes an `expose_to_internet: false` flag controlling external exposure.
- `all.vars.networks`: multi-network dictionary:
  - `lab01`: `192.168.1.0/24` (`255.255.255.0`), gw `192.168.1.1`, DNS `192.168.1.2` / `8.8.8.8`, `dhcp.libvirt: false`, `dhcp.static` `.2–.100`, `dhcp.pool` `.101–.200`, `dhcp.load_balancers` `.240–.250`.
  - `lab02`: `192.168.2.0/24` (`255.255.255.0`), gw `192.168.2.1`, DNS `192.168.2.2` / `8.8.8.8`, `dhcp.libvirt: true`, `dhcp.pool` `.101–.200`, `dhcp.load_balancers` `.240–.250`.
- `all.vars.iso_images`: defines only `base_dir: /home/{{ target_user }}/ISO` (no manual OS catalog). `UnattendedISOImage` auto-discovers source images in `<base_dir>/<Manufacturer>/<Product>/<Family>/<Version>/<Architecture>/`, detects builders (`windows` + WIM XML edition inspection, `kickstart`, `autoinstall`, `autoyast`, `agama`, `esxi`, `openwrt`) from image contents, caches `virtio-win.iso` in `<base_dir>/Microsoft/Windows/`, skips existing `*unattended.{iso,img}` unless `force: true`, and filters via `manufacturer`, `product`, `family`, `version`, `architecture`, `edition` (default `"*"`).
- `all.children`:
  - `PhysicalMachines` (`virtual: false`) → `DellPrecision7550`
  - `VirtualMachines` (`virtual: true`) → `DomainController`, `LclLnxLabIPAM01`, `LclLnxLabPSQL01` (hardware specs + `nics:`)
  - `UbuntuDesktops` / `FedoraWorkstations` → `DellPrecision7550` (dual-mode CLI/AWX: `ansible_connection` auto-switches to `ssh` when `awx_job_id` is defined and `local` on CLI; `ansible_become_exe` picks `sudo.ws` from target `os` metadata on Ubuntu 26+)
  - `UbuntuServers` → dedicated group for Ubuntu 26.04+ Linux servers (`ansible_connection: ssh`; `EssentialTools` and `ubuntu-autoinstall.yaml.j2` install classic `sudo` and switch `/etc/alternatives/sudo` to `/usr/bin/sudo.ws`)
  - `LibvirtHypervisors` → `DellPrecision7550` (`create_networks: ["lab01"]`)
  - `WindowsDomainServices` → `DomainController` (`ansible_host: "{{ networks[nics.nic01.source].dns.primary }}"`, SSH + PowerShell, `Administrator`, uses `~/.ssh/id_ed25519` on CLI and AWX Machine Credential in AWX; collections declared in `collections/requirements.yml`)
  - `PostgreSQL` → `DellPrecision7550`, `LclLnxLabPSQL01`
  - `pgAdmin` → `DellPrecision7550`
  - `KubernetesClusters` → `Precision7550` (`k8s_local_master` → `DellPrecision7550`, `allow_running_pods: true`, `bind_to_interface: "lab01"`, `deploys: {AWX, GitLab, Keycloak, Backstage, ArgoCD, Crossplane, Kaniko, Headlamp, HubbleUI, RomM}`), `k8s_main`, `k8s_aws`.

### Roles Layout (`ansible.cfg` `roles_path`)
Roles are grouped into category subdirectories resolved automatically via `roles_path` in `ansible.cfg` (playbooks and `Deploys` reference roles by their short name):
- `roles/Workstation/`: `EssentialTools`, `UbuntuGnomeCustomization`, `GoogleChrome`, `GoogleAntigravityIDE`, `Thunderbird`, `InSync`, `OpenLogi`, `Spotify`
- `roles/Virtualization/`: `KVM`, `UnattendedISOImage`, `VM`
- `roles/Infrastructure/`: `NetworkValidation`, `Docker`, `SplitDNS`
- `roles/DBManagers/`: `PostgreSQL`, `pgAdmin`
- `roles/Kubernetes/`: `Master`, `CNICilium`, `MetalLB`, `CertManager`, `StorageClass`, `Deploys`, `ExternalGateway`
- `roles/KubernetesApps/`: `AWXOperator`, `AWX`, `GitLabCEOmnibus`, `Keycloak`, `Backstage`, `ArgoCD`, `Crossplane`, `Kaniko`, `Headlamp`, `HubbleUI`, `RomM`
- `roles/WindowsServer/`: `ActiveDirectoryDomainServices`, `DNS`, `DHCP`

### Playbooks
- `playbooks/DellPrecision7550.yml` (`hosts: DellPrecision7550`, `become: true`) — run with:
  ```bash
  ansible-playbook playbooks/DellPrecision7550.yml -K --ask-vault-pass
  ```
  Runs `NetworkValidation`, desktop roles (`EssentialTools`, `UbuntuGnomeCustomization`, `GoogleChrome`, `GoogleAntigravityIDE`, `Thunderbird`, `InSync`, `OpenLogi`, `Spotify`), `KVM` (creates bridges/networks listed in `create_networks`), `Docker`, `PostgreSQL`, `pgAdmin` (when in `pgAdmin` group), K8s core (`Master`, `CNICilium`, `MetalLB`, `CertManager`, `StorageClass`, `SplitDNS`), `Deploys` (dynamically invokes all workloads declared under `Precision7550.vars.deploys`), and `ExternalGateway` (exposes apps with `expose_to_internet: true` over `domains.external` via Traefik v3 + Let's Encrypt wildcard TLS + CrowdSec + optional `oauth2-proxy` + IP allowlist).
- `playbooks/DomainController.yml` (`hosts: localhost` for `NetworkValidation`, then `hosts: WindowsDomainServices` for `ActiveDirectoryDomainServices`, `DNS`, `DHCP`) — run with:
  ```bash
  ansible-playbook playbooks/DomainController.yml --ask-vault-pass
  ```
- `playbooks/BuildISOs.yml` (`hosts: LibvirtHypervisors`, `become: true`) — runs `UnattendedISOImage` to bake unattended Windows, RHEL/Alma/Rocky/Fedora Kickstart, Ubuntu Autoinstall, openSUSE AutoYaST/Agama, VMware ESXi 8/9 Kickstart, and pre-baked OpenWRT `.img` images in series:
  ```bash
  ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass
  ```
- `playbooks/CreateVMs.yml` (`hosts: LibvirtHypervisors`, `become: true`) — runs `VM` to provision all VMs in `VirtualMachines` assigned to the hypervisor (or a specific VM via `-e kvm_vm_only=<VM>`):
  ```bash
  ansible-playbook playbooks/CreateVMs.yml -K
  ```
- `playbooks/RunRole.yml` (`hosts: "{{ target_hosts | default('none') }}"`, `become: "{{ run_become | default(true) | bool }}"`) — generic AWX-Survey-friendly playbook to run any role or comma-separated/list of roles (`target_roles`) on any host/group (e.g., `UbuntuServers`, `PostgreSQL`, `DellPrecision7550`):
  ```bash
  ansible-playbook playbooks/RunRole.yml -K --ask-vault-pass -e "target_hosts=UbuntuServers" -e "target_roles=EssentialTools,PostgreSQL"
  ```

---

## Known Environment Gotchas & Lessons Learned

- **Ubuntu 26.04 specifics (Desktop & Server)**: Uses `dracut` (wrapped by `update-initramfs -u -k all` on Debian/Ubuntu — avoid `dracut --regenerate-all` which fails on orphaned `/lib/modules/*` dirs), `sudo-rs` default (`ansible.cfg` sets `become_flags = -S -n`, `UbuntuDesktops` selects `sudo.ws` from target `os` metadata, and `EssentialTools` + `ubuntu-autoinstall.yaml.j2` install classic `sudo` and run `update-alternatives --set sudo /usr/bin/sudo.ws`), `containerd v2.4.2`, PostgreSQL 18, Python 3.14 (`crypt` removed — use `openssl passwd -6`).
- **AWX compatibility**: `collections/requirements.yml` installs Windows collections on AWX Project Sync; `inventory.yml` auto-switches `DellPrecision7550` (`local` → `ssh`) and `WindowsDomainServices` SSH key when `awx_job_id` is defined; pass `target_user` in AWX Inventory Vars or Extra Vars (with automatic fallback to `ansible_user`). Never add `roles/requirements.yml` without also setting `ANSIBLE_ROLES_PATH` in AWX.
- **`psql` variable interpolation**: `psql -c` does NOT expand `:'var'` / `:"var"` placeholders; always pass SQL over stdin with `psql -f -`.
- **Jinja2 templates & inline Python**:
  - Avoid `-%}` on indented YAML templates (Ansible has `trim_blocks=True` and `-%}` eats leading spaces).
  - Never put literal `{{` or `}}` inside inline `python3 -c` scripts in Ansible tasks (Jinja2 will parse them).
  - Quote YAML strings containing `: ` (e.g., `NOPASSWD:ALL` in Ubuntu `late-commands`).
- **Unattended ISO Baking (`UnattendedISOImage`)**:
  - `xorriso -ls` exits `0` even on missing paths unless `-return_with SORRY 32` is passed.
  - `xorriso -as mkisofs` does not accept `-udf`; use `-iso-level 3 -J -joliet-long -relaxed-filenames` with `efisys_noprompt.bin`.
  - Windows Server 2025 Setup (`setuphost.exe`) throws `0x80070103 - 0x40031` if `Microsoft-Windows-PnpCustomizationsWinPE` or `qxldod` is used in WinPE; stage only `vioscsi`/`viostor`/`NetKVM` in `\$WinPEDriver$` (auto-scanned natively) and install `virtio-win-gt-x64.msi` post-boot.
  - Ubuntu Subiquity offline install: use `apt.fallback: offline-install` and install `qemu-guest-agent` best-effort in `late-commands`.
- **Platform Apps**:
  - **AWX**: Rewrite `gcr.io/kubebuilder/kube-rbac-proxy:v0.15.0` → `quay.io/brancz/kube-rbac-proxy:v0.15.0`; `ReadWriteOnce` projects PVC.
  - **GitLab CE 19.6**: Copy CA via `FileUtils.cp` (`EROFS`), `max_locks_per_transaction = 512`, `monitoring_whitelist`, `organization_id` on `Doorkeeper::Application`.
  - **Backstage / RHDH 1.9**: `emptyDir` at `/opt/app-root/src/dynamic-plugins-root`, `ensureExists: false` + `ensureSchemaExists: true`, `dangerouslyAllowSignInWithoutUserInCatalog: true` inside each resolver, built-in `backstage-plugin-kubernetes` + `backstage-plugin-kubernetes-backend-dynamic` with read-only `backstage-k8s-reader` RBAC and HomeLab component catalog.
  - **Headlamp & Hubble UI**: `Headlamp` auto-provisions its Keycloak OIDC client, configures `kube-apiserver` OIDC flags (keeping backups outside `/etc/kubernetes/manifests/`), provides a `headlamp-admin-token` fallback Secret, and mounts a combined CA bundle (`SSL_CERT_FILE`). `HubbleUI` enables Cilium Hubble Relay + UI and exposes `https://hubble.<domain>` (`CNICilium` auto-preserves `hubble.ui.enabled` when `HubbleUI` is in `deploys:`).
  - **Argo CD v3.x**: `kubectl apply --server-side --force-conflicts`.
  - **RomM 5.4.1**: `ROMM_DB_DRIVER=postgresql`, set `enableServiceLinks: false` + explicit `ROMM_PORT: "8080"` (K8s Service named `romm` otherwise injects `ROMM_PORT=tcp://<ip>:80` and breaks nginx), Folder Structure B requires explicit `filesystem.structure` in `/romm/config/config.yml`, merge system + HomeLab CA into one bundle mounted over `/etc/ssl/certs/ca-certificates.crt` with `REQUESTS_CA_BUNDLE` & `CURL_CA_BUNDLE` (never set `SSL_CERT_FILE` — RomM's `/docker-entrypoint.sh` reads any `*_FILE` env var into an env var and triggers `Argument list too long`).
  - **Windows Server AD DS & DNS (`ansible.windows` 3.3.0)**: Use native `DnsServer` PowerShell cmdlets instead of buggy `win_dns_zone`. Windows Server 2025 AD DS enforces LDAP signing by default; `ActiveDirectoryDomainServices` issues a `homelab-ca` `cert-manager` LDAPS certificate (FQDN + IP SANs), installs it + Root CA on `DomainController`, reloads NTDS online (`renewServerCertificate`), and `Keycloak` binds over `ldaps://<dc_ip>:636` using `KC_TRUSTSTORE_PATHS`.

---

## Validation Workflow

Because playbooks load encrypted `vault/vault.yml`, validate edits safely without decrypting the vault:
1. Validate YAML syntax, Jinja2 template rendering (`trim_blocks=True`), and inline Python AST (`ast.parse`) + absence of `{{`/`}}`.
2. Confirm `roles/DBManagers/PostgreSQL/` contains no app-specific references.
3. Verify inventory with `ansible-inventory -i inventory.yml --graph` and test roles with temporary `--check` playbooks passing dummy `-e vault_*` values.
