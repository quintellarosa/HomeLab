# HomeLab Ansible Automation

End-to-end Infrastructure-as-Code automation for rebuilding and operating a personal HomeLab — from a freshly installed Linux workstation all the way to KVM virtual networks, unattended OS ISO images, virtual machines, a Windows Server 2025 Domain Controller, PostgreSQL, a Kubernetes cluster, and self-hosted platform applications.

---

## Motivation

The primary goal of this repository is **catastrophe recovery and repeatability**:

- **Zero-to-ready rebuilds**: If the workstation is reformatted or hardware fails, running the playbooks restores the desktop environment, virtualization layer, networking, databases, Kubernetes cluster, and platform apps consistently without manual steps.
- **Inventory as the single source of truth**: Environment topology (`domains`, `networks`, `iso_images`, `VirtualMachines`, `KubernetesClusters`, and per-cluster `deploys:`) lives in [`inventory.yml`](inventory.yml). Inventory variables always prevail over role defaults.
- **Cross-distro & host-agnostic roles**: All Linux roles support `Debian`, `RedHat`, and `Suse` OS families using only `ansible.builtin.*` modules (no external Galaxy collection requirements on Linux) and work on both bare-metal workstations and virtual machines.
- **No hardcoded user assumptions**: Paths and ownership resolve dynamically from the user running Ansible (`target_user`, falling back to `SUDO_USER` / `USER`).

---

## Folder Structure

```text
HomeLab/
├── ansible.cfg                # Inventory path, multi-directory roles_path, callback settings
├── inventory.yml              # Single source of truth for networks, ISOs, hosts, VMs, and K8s deploys
├── AGENTS.md                  # Repository architecture rules and environment notes
├── README.md                  # Repository documentation
├── collections/
│   └── requirements.yml       # Galaxy collections for Windows Server roles (auto-installed by AWX Project Sync)
├── playbooks/
│   ├── DellPrecision7550.yml  # Full workstation, KVM, Docker, PostgreSQL, K8s & app stack setup (tagged per role)
│   ├── DomainController.yml   # Windows Server 2025 AD DS, DNS, and DHCP provisioning (tagged per role)
│   ├── BuildISOs.yml          # Unattended Windows, RHEL/Fedora, and Ubuntu ISO builder
│   ├── CreateVMs.yml          # KVM/libvirt virtual machine provisioning from VirtualMachines group
│   └── RunRole.yml            # Generic AWX/CLI runner for arbitrary target_hosts + target_roles
├── vault/
│   ├── vault.yml              # Encrypted single Ansible Vault file (gitignored — local only)
│   └── vaultExample.yml       # Unencrypted template documenting every required/optional vault key
└── roles/
    ├── Workstation/           # Desktop tools, GNOME settings, browsers, IDE, sync & peripherals
    ├── Virtualization/        # KVM hypervisor, unattended ISO baking, and VM provisioning
    ├── Infrastructure/        # Network validation, Docker, and Split-DNS
    ├── DBManagers/            # Database engines and database administration tools (PostgreSQL, pgAdmin)
    ├── Kubernetes/            # K8s control plane, CNI, MetalLB, cert-manager, storage, dispatcher & external gateway
    ├── KubernetesApps/        # Cluster workloads dispatched dynamically via cluster deploys:
    └── WindowsServer/         # Windows Server Active Directory, DNS, and DHCP roles
```

### Playbook Quick Reference

```bash
# Provision the workstation, KVM bridges, Docker, PostgreSQL, Kubernetes, and all cluster apps
ansible-playbook playbooks/DellPrecision7550.yml -K --ask-vault-pass

# Bake unattended OS ISO images (all folders missing an unattended ISO, or filtered/forced)
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e "manufacturer=Microsoft" -e "force=true"
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e 'product="Red Hat Enterprise Linux"'
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e "product=Windows" -e "family=Server" -e "edition=Standard" -e "force=true"

# Provision KVM virtual machines (all VMs for this hypervisor, or a single VM via kvm_vm_only)
ansible-playbook playbooks/CreateVMs.yml -K

# Configure Windows Server 2025 Domain Controller (AD DS, DNS, DHCP)
ansible-playbook playbooks/DomainController.yml --ask-vault-pass

# Run specific role(s) on any host or group (e.g., Ubuntu 26.04 servers, PostgreSQL, or AWX Survey)
ansible-playbook playbooks/RunRole.yml -K --ask-vault-pass -e "target_hosts=UbuntuServers" -e "target_roles=EssentialTools,PostgreSQL"
```

---

## Inventory File Structure (`inventory.yml`)

[`inventory.yml`](inventory.yml) is split into global variables (`all.vars`) and functional host groups (`all.children`).

### 1. Global Variables (`all.vars`)

| Key | Purpose |
| --- | --- |
| `domains` | Internal and external DNS domains (`domains.internal` for LAN/AD/internal Ingress e.g. `quintellarosa.home`; `domains.external` for public internet exposure e.g. `quintellarosa.com`). |
| `target_user` | Resolves the Linux target user: pass `target_user` in AWX Inventory/Extra Vars (falls back to `ansible_user` from AWX Machine Credential, then local `SUDO_USER` / `USER` on CLI). |
| `networks` | Multi-network catalog (`lab01`, `lab02`, etc.) defining subnets, gateways, DNS servers, and DHCP/LoadBalancer IP ranges. |
| `iso_images` | Defines `base_dir` (`/home/{{ target_user }}/ISO`) — the root directory auto-discovered in place by `UnattendedISOImage` and `VM` without needing a manual OS catalog. |

### 2. Host Groups (`all.children`)

| Group | Purpose |
| --- | --- |
| `PhysicalMachines` | Bare-metal machines (`virtual: false`), their OS metadata, and host bridge NIC MAC addresses (`nics:`). |
| `VirtualMachines` | KVM virtual machines (`virtual: true`) with hardware specs, storage/PCI passthrough, NICs, and installation ISO metadata. |
| `UbuntuDesktops` / `FedoraWorkstations` | Workstation connection and privilege escalation settings (CLI uses `local`; AWX auto-switches to `ssh` via `awx_job_id`; selects `sudo.ws` from target `os` metadata on Ubuntu 26+). |
| `UbuntuServers` | Ubuntu 26.04+ Linux servers managed over SSH (`EssentialTools` and the Ubuntu Autoinstall ISO switch `/usr/bin/sudo` to classic `sudo.ws` so passworded `become` works in both CLI and AWX). |
| `LibvirtHypervisors` | Hosts running KVM/libvirt and the list of virtual networks they own (`create_networks: ["lab01"]`). |
| `WindowsDomainServices` | Windows Server Domain Controller connection settings (`ansible_connection: ssh`, `ansible_shell_type: powershell`, `ansible_host` derived from `networks[nics.nic01.source].dns.primary`). |
| `PostgreSQL` | Hosts running PostgreSQL (local workstation or dedicated DB VM). |
| `pgAdmin` | Hosts where pgAdmin 4 should be installed, with object-like `pgadmin:` overrides (`pgadmin.mode`, `pgadmin.state`, `pgadmin.apparmor.enabled`, etc.). |
| `KubernetesClusters` | One child group per cluster (`Precision7550`, `k8s_main`, `k8s_aws`), each defining `k8s_cluster`, `attached_networks`, `cni`, master/worker nodes (`allow_running_pods`, `bind_to_interface`), and a `deploys:` dictionary. |

### 3. Cluster Workloads (`deploys:`)

Kubernetes applications are **not** listed individually in playbooks. Instead, each cluster declares its workloads under `deploys:` using object-like nested keys (recursively merged over each role's `<app>_deploy_defaults` so inventory always wins), and the `Deploys` role runs them in dependency order:

```yaml
Precision7550:
  vars:
    k8s_cluster: "local"
    attached_networks: ["lab01"]
    cni: "cilium"
    external_gateway:
      bind_ip: "192.168.15.200"
      cert_issuer: "letsencrypt-prod"
      ip_allowlist: []
    deploys:
      AWX:
        expose_to_internet: false
        postgresql:
          host: "{{ networks.lab01.gateway }}"
          port: 5432
          sslmode: "prefer"
          database: "awx"
          user: "awx"
      ArgoCD: {}
      Crossplane: {}
      Kaniko: {}
      Headlamp: {}
      HubbleUI: {}
      RomM:
        postgresql:
          host: "{{ networks.lab01.gateway }}"
          port: 5432
          database: "romm"
          user: "romm"
        library:
          host_path: "/home/{{ target_user }}/Google Drive/Games"
          folder_structure: "B"
```

---

## Single Vault File (`vault/vault.yml`)

All local CLI credentials and sensitive keys live in a **single encrypted Ansible Vault file**: `vault/vault.yml`. It is listed in [`.gitignore`](.gitignore) so it is never pushed to public GitHub; playbooks load it **conditionally** (`include_vars` when present on disk) so AWX can run directly from the public repository without requiring `vault/vault.yml` in Git. There are no scattered `group_vars/` or `host_vars/` secret files.

[`vault/vaultExample.yml`](vault/vaultExample.yml) documents every required and optional variable with placeholder values. On a total lab rebuild, copy `vault/vaultExample.yml` to `vault/vault.yml`, fill in your passwords, and encrypt it (or restore your private backup copy).

### Managing the Vault

```bash
# Create vault/vault.yml from the example template
cp vault/vaultExample.yml vault/vault.yml
ansible-vault encrypt vault/vault.yml

# Edit secrets in place
ansible-vault edit vault/vault.yml

# View decrypted contents without editing
ansible-vault view vault/vault.yml
```

### Secret Groups Documented in `vault/vaultExample.yml`

| Area | Variables |
| --- | --- |
| Windows Domain Controller | `vault_win_ad_safe_mode_password` |
| Unattended ISO Builder | `vault_vm_windows_admin_password`, `vault_vm_linux_password` |
| AWX | `vault_awx_pg_password`, `vault_awx_admin_password` |
| GitLab CE Omnibus | `vault_gitlab_pg_password`, `vault_gitlab_root_password` |
| Keycloak | `vault_keycloak_pg_password`, `vault_keycloak_admin_password`, `vault_keycloak_ad_bind_password` *(optional)* |
| Backstage | `vault_backstage_pg_password` *(optional OIDC/GitLab/backend secrets auto-sync if omitted)* |
| Argo CD | `vault_argocd_admin_password` *(optional OIDC secret auto-syncs from Keycloak)* |
| Headlamp | `vault_headlamp_oidc_client_secret` *(optional — auto-syncs from Keycloak)* |
| Kaniko | `vault_kaniko_docker_config_json` or `vault_kaniko_registry_host` / `username` / `password` *(optional — for pushing to authenticated registries)* |
| External Gateway / Let's Encrypt | `vault_letsencrypt_email`, `vault_cloudflare_api_token` *(Cloudflare `Zone:DNS:Edit` token for wildcard `*.domains.external` TLS; optional CrowdSec/oauth2-proxy keys auto-generate if omitted)* |
| PostgreSQL | `vault_postgresql_postgres_password` *(optional — sets the `postgres` superuser password across all `PostgreSQL` hosts)* |
| pgAdmin 4 | `vault_pgadmin_default_email`, `vault_pgadmin_default_password`, `vault_pgadmin_oidc_client_secret` *(all optional — auto-generates local password & auto-syncs Keycloak OIDC)* |
| RomM | `vault_romm_pg_password` *(optional JWT, OIDC, IGDB, ScreenScraper, SteamGridDB, RetroAchievements keys)* |

---

## How to Use the `networks` Structure

Virtual networks are declared centrally under `all.vars.networks` in [`inventory.yml`](inventory.yml). Every networking role reads from this dictionary so bridge names, subnets, gateways, DNS servers, DHCP scopes, and MetalLB pools never drift out of sync.

### Schema & Example

```yaml
all:
  vars:
    domains:
      internal: "quintellarosa.home"
      external: "quintellarosa.com"
    networks:
      lab01:
        base: "192.168.1.0"
        prefix_length: 24
        netmask: "255.255.255.0"
        gateway: "192.168.1.1"
        dns:
          primary: "192.168.1.2"
          secondary: "8.8.8.8"
        dhcp:
          libvirt: false                 # DHCP handled externally (e.g., Windows Server DHCP)
          static:
            start: "192.168.1.2"
            end: "192.168.1.100"
          pool:
            start: "192.168.1.101"
            end: "192.168.1.200"
          load_balancers:
            start: "192.168.1.240"
            end: "192.168.1.250"

      lab02:
        base: "192.168.2.0"
        prefix_length: 24
        netmask: "255.255.255.0"
        gateway: "192.168.2.1"
        dns:
          primary: "192.168.2.2"
          secondary: "8.8.8.8"
        dhcp:
          libvirt: true                  # Libvirt dnsmasq serves dhcp.pool directly
          pool:
            start: "192.168.2.101"
            end: "192.168.2.200"
          load_balancers:
            start: "192.168.2.240"
            end: "192.168.2.250"
```

### How Roles Consume `networks`

1. **`NetworkValidation`** validates CIDR math, verifies `gateway`, `dns.primary`, `static`, `pool`, and `load_balancers` ranges fall inside each subnet without overlapping each other, verifies cross-network disjointness, and checks for collisions with the host's physical LAN and Kubernetes CIDRs.
2. **`KVM`** creates a libvirt NAT network and bridge named identically to each entry in a hypervisor's `create_networks:` list (e.g., `lab01`), applies the matching MAC from the host's `nics:` if present, and enables or disables libvirt's built-in DHCP according to `dhcp.libvirt`.
3. **`SplitDNS`** configures host `systemd-resolved` and Kubernetes CoreDNS to forward `~<domain>` queries to `networks.<iface>.dns.primary`.
4. **`Master`**, **`CNICilium`**, **`MetalLB`**, and **`PostgreSQL`** bind to the network named in `bind_to_interface` / `attached_networks` / `create_networks`, and `MetalLB` automatically assigns its IP pool from `dhcp.load_balancers`.
5. **`DNS`** and **`DHCP`** (on Windows Server) build the authoritative forward/reverse zones, wildcard ingress A record (`dhcp.load_balancers.start`), and DHCP scope (`dhcp.pool`, router `gateway`, DNS `dns.primary`).

---

## How to Use the ISO Images Structure & `UnattendedISOImage` Role

The `UnattendedISOImage` role is **100% filesystem auto-discovered** — you never have to register individual OSes or versions in `inventory.yml`. Only the root directory path is required under `all.vars` in [`inventory.yml`](inventory.yml):

```yaml
all:
  vars:
    iso_images:
      base_dir: "/home/{{ target_user }}/ISO"
```

### Required 5-Level Folder Structure

Download your source OS images manually into a 5-level hierarchy under `iso_images.base_dir`:

```text
<base_dir>/
└── <Manufacturer>/
    └── <Product>/
        └── <Family>/
            └── <Version>/
                └── <Architecture>/
                    ├── <original downloaded source image>.iso   (or .img / .img.gz for OpenWRT)
                    └── <Product> <Family> <Version> [<Edition>] <Architecture> - unattended.iso
```

#### Concrete Layout Example

```text
~/ISO/
├── Microsoft/
│   └── Windows/
│       ├── virtio-win.iso                      # Auto-downloaded here (or drop virtio.iso / virtio-win.iso manually)
│       ├── Server/2025/x86/
│       │   ├── 26100...SERVER_EVAL_x64FRE_en-us.iso
│       │   ├── Windows Server 2025 Standard x86 - unattended.iso
│       │   └── Windows Server 2025 Datacenter x86 - unattended.iso
│       └── Desktop/11/x86/
│           ├── Win11_24H2_English_x64.iso
│           └── Windows Desktop 11 Pro x86 - unattended.iso
├── Red Hat/
│   ├── Enterprise Linux/Server/10/x86/
│   │   └── Red Hat Enterprise Linux 10.3 x86 - unattended.iso
│   └── Fedora/Server/45/x86/
├── AlmaLinux.org/Alma Linux/Server/10/x86_64/
├── Canonical/Ubuntu/Server/26/x86/
│   ├── ubuntu-26.04.1-live-server-amd64.iso
│   └── Ubuntu Server 26.04 x86 - unattended.iso
├── SUSE/openSUSE/
│   ├── Leap/15/x86/                            # Auto-detected as AutoYaST
│   ├── Leap/16/x86/                            # Auto-detected as Agama
│   └── Tumbleweed/Rolling/x86/                 # Auto-detected as Agama
├── Broadcom/vSphere/ESXi/8/x86/
│   ├── VMware VMvisor Installer - 8.0U3.iso
│   └── VMware ESXi 8.0U3 x86 - unattended.iso
└── OpenWRT/OpenWRT/Router/25/x86/
    ├── openwrt-25.12.5-x86-64-generic-ext4-combined-efi.img
    └── OpenWRT Router 25.12.5 x86 - unattended.img
```

### How Auto-Discovery Works

- **Automatic builder detection**: Each source file's contents are inspected to choose the right builder (`windows`, `kickstart`, `autoinstall`, `autoyast`, `agama`, `esxi`, or `openwrt`) automatically.
- **In-place build detection**: If a folder already contains a matching `* - unattended.{iso,img}`, it is skipped unless `force=true` is passed (which rebuilds and overwrites it).
- **Windows editions & VirtIO**: Multi-edition Windows ISOs have their `install.wim`/`install.esd` XML metadata inspected automatically, defaulting to `Standard` + `Datacenter` (Desktop Experience) for Windows Server and `Pro` for Windows Desktop (filterable via `edition`). VirtIO drivers are cached in `<base_dir>/Microsoft/Windows/virtio-win.iso` (existing `virtio-win.iso` or `virtio.iso` files there are reused automatically).
- **Human-managed downloads**: OS source ISOs/IMGs are downloaded by you into the target folder; the role never downloads OS ISOs from the internet.

### Running `UnattendedISOImage` from the CLI

Use [`playbooks/BuildISOs.yml`](playbooks/BuildISOs.yml) with any combination of the six case-insensitive filters (`manufacturer`, `product`, `family`, `version`, `architecture`, `edition` — omitted or `"*"` matches all) and `force=true`:

```bash
# Build every folder that has a source image but no '* - unattended.{iso,img}' yet
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass

# Process only Microsoft images (and force overwrite existing unattended ISOs)
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e "manufacturer=Microsoft" -e "force=true"

# Process only Red Hat Enterprise Linux (excludes Fedora and everything else)
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e 'product="Red Hat Enterprise Linux"'

# Process only Windows Server (excludes Windows Desktop)
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e "product=Windows" -e "family=Server"

# Process only Windows Server Standard edition (force overwrite)
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e "product=Windows" -e "family=Server" -e "edition=Standard" -e "force=true"

# Process only VMware ESXi 8/9, openSUSE, or OpenWRT
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e "family=ESXi"
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e "product=openSUSE"
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e "manufacturer=OpenWRT"

# Filter by minor version or architecture alias (x86 / x86_64 / amd64 all match each other)
ansible-playbook playbooks/BuildISOs.yml -K --ask-vault-pass -e "product=Ubuntu" -e "version=26.04" -e "architecture=amd64" -e "force=true"
```

---

## How to Use the `VirtualMachines` Structure

Virtual machines are declared under `all.children.VirtualMachines.hosts` in [`inventory.yml`](inventory.yml) and provisioned by the `VM` role via [`playbooks/CreateVMs.yml`](playbooks/CreateVMs.yml).

### VM Definition Schema

```yaml
VirtualMachines:
  vars:
    virtual: true
  hosts:
    # Example 1: Windows VM with PCIe NVMe SSD passthrough
    DomainController:
      hypervisor: "DellPrecision7550"
      start_on_host_boot: true
      architecture:
        name: x86_64
        alias: amd64
      cpu:
        sockets: 1
        cores: 2
        threads: 2
      ram:
        amount: 8192
        unit: MiB
        shared: false
      chipset: q35
      firmware:
        type: UEFI
        # path: /usr/share/OVMF/OVMF_CODE.fd   # Optional explicit firmware override
      pci:
        device0: Samsung PM9A1                 # Match by name tokens, BDF (0000:02:00.0), or vendor:device
        type: SSD                              # Storage types: SSD, NVMe, HDD, disk, storage
        format: false                          # true = wipe partition table before install; false = keep existing OS/data
      nics:
        nic01:
          source: "lab01"
          device_model: virtio-net-pci
          mac_address: "56:54:00:00:01:02"
      os:
        manufacturer: "Microsoft"
        name: "Windows"
        family: "Server"
        version: "2025"
        edition: "Standard"
        iso: "Windows Server 2025 Standard x86 - unattended.iso"

    # Example 2: Linux VM with virtual qcow2 disk
    LclLnxLabPSQL01:
      hypervisor: "DellPrecision7550"
      start_on_host_boot: true
      architecture:
        name: x86_64
        alias: amd64
      cpu:
        sockets: 1
        cores: 2
        threads: 2
      ram:
        amount: 4096
        unit: MiB
        shared: false
      chipset: q35
      firmware:
        type: UEFI
      disks:
        disk01:
          size: 20
          unit: GiB
      nics:
        nic01:
          source: "lab01"
          device_model: virtio-net-pci
          mac_address: "56:54:00:00:01:15"
      os:
        manufacturer: "Red Hat"
        name: "Enterprise Linux"
        family: "Server"
        version: "10"
        iso: "Red Hat Enterprise Linux 10.3 x86 - unattended.iso"
```

### Deterministic MAC-to-IP Addressing

Each NIC's IP address is derived automatically from `nics.<nic>.mac_address` and its attached `networks.<source>` subnet:

| Condition | Result | Example |
| --- | --- | --- |
| No `mac_address` defined | NIC uses **DHCP** | Automatic IP assignment |
| `/24` network | First 3 octets of `base` + last **1** MAC octet (hex → dec) | `lab01` (`192.168.1.0/24`) + `56:54:00:00:01:02` → **`192.168.1.2/24`**<br>`lab01` (`192.168.1.0/24`) + `56:54:00:00:01:15` → **`192.168.1.21/24`** |
| `/16` network | First 2 octets of `base` + last **2** MAC octets (hex → dec) | `172.16.0.0/16` + `56:54:00:00:02:15` → **`172.16.2.21/16`** |
| `/8` network | First 1 octet of `base` + last **3** MAC octets (hex → dec) | `10.0.0.0/8` + `56:54:00:05:02:15` → **`10.5.2.21/8`** |

- Gateway, netmask/prefix length, primary/secondary DNS, and search `domain` are populated from `networks.<source>` and `all.vars.domains.internal`.
- The `VM` role builds a tiny per-VM **`HOMELABCFG`** seed ISO (`<vm>-netcfg.iso`) containing `homelab-netcfg.json`, `apply-network.sh` (NetworkManager + Netplan), and `apply-network.ps1` (Windows PowerShell) so unattended OS installs apply the static IP and hostname automatically on first boot.
- On networks where `dhcp.libvirt: true`, the `VM` role also registers static `<host mac='...' ip='...'/>` reservations in libvirt DHCP.
- PCI passthrough safety checks refuse to attach or format any controller hosting a mounted host filesystem, active swap, LVM/dm holder, or a device already held by another running VM.

### Running `playbooks/CreateVMs.yml`

```bash
# Provision all VMs assigned to this hypervisor
ansible-playbook playbooks/CreateVMs.yml -K

# Provision a single VM
ansible-playbook playbooks/CreateVMs.yml -K -e "kvm_vm_only=LclLnxLabIPAM01"

# Provision a subset of VMs
ansible-playbook playbooks/CreateVMs.yml -K -e '{"kvm_vm_only": ["LclLnxLabIPAM01", "LclLnxLabPSQL01"]}'

# Define VMs without starting them immediately
ansible-playbook playbooks/CreateVMs.yml -K -e "kvm_vm_start=false"

# Force recreate an existing VM (virtual disks are preserved unless kvm_vm_delete_disks_on_recreate=true)
ansible-playbook playbooks/CreateVMs.yml -K -e "kvm_vm_only=LclLnxLabIPAM01" -e "kvm_vm_force_recreate=true"
```

---

## Available Role Groups

Roles are organized into **7 category directories** under `roles/` and resolved automatically via `roles_path` in [`ansible.cfg`](ansible.cfg) so playbooks and `Deploys` reference every role by its short name:

```ini
roles_path = roles:roles/Workstation:roles/Virtualization:roles/Infrastructure:roles/DBManagers:roles/Kubernetes:roles/KubernetesApps:roles/WindowsServer
```

### 1. `roles/Workstation/`
Desktop packages, UI customization, and personal productivity tools.

| Role | Description |
| --- | --- |
| `EssentialTools` | Installs baseline CLI utilities and developer tools across Debian, RedHat, and SUSE. |
| `UbuntuGnomeCustomization` | Applies GNOME desktop appearance, dock, keyboard, and usability preferences. |
| `GoogleChrome` | Configures the official Google Chrome repository and installs Google Chrome. |
| `GoogleAntigravityIDE` | Downloads and installs the latest official Google Antigravity IDE, CLI symlinks, desktop entries, shell completions, and AppArmor profile. |
| `Thunderbird` | Installs Mozilla Thunderbird mail client. |
| `InSync` | Configures the official Insync repository and installs Insync for Google Drive sync. |
| `OpenLogi` | Installs the latest SHA-256-verified `AprilNEA/OpenLogi` release package (`.deb`/`.rpm`), reloads Logitech HID++ udev rules, and enables `openlogi-agent.service`. |
| `Spotify` | Configures the official Spotify DEB822 repository (`https://repository.spotify.com`) and installs `spotify-client` on Debian/Ubuntu (or installs `com.spotify.Client` via Flathub Flatpak on RedHat/SUSE). |

### 2. `roles/Virtualization/`
KVM hypervisor setup, hands-free OS ISO remastering, and VM lifecycle provisioning.

| Role | Description |
| --- | --- |
| `KVM` | Installs QEMU/KVM, libvirt, virt-manager, OVMF, and `swtpm`; configures polkit/group access, IOMMU/VFIO PCIe passthrough, graceful VM shutdown on host poweroff, and reconciles libvirt NAT networks declared in `create_networks`. |
| `UnattendedISOImage` | Auto-discovers downloaded source images under `iso_images.base_dir` (`<Manufacturer>/<Product>/<Family>/<Version>/<Architecture>/`), inspects each image to pick the matching builder (`windows` with WIM XML edition discovery, `kickstart`, `autoinstall`, `autoyast`, `agama`, `esxi`, `openwrt`), skips folders that already contain an `*unattended.{iso,img}` unless `force: true` is set, supports filtering via `manufacturer`, `product`, `family`, `version`, `architecture`, and `edition` (`"*"` = all), and caches VirtIO drivers inside `<base_dir>/Microsoft/Windows/virtio-win.iso`. |
| `VM` | Provisions KVM/libvirt VMs from the `VirtualMachines` inventory group (all VMs or filtered via `kvm_vm_only`), including `.qcow2` disks, PCIe passthrough with `type`/`format` support and host-disk safety guards, MAC-to-IP derivation, and per-VM `HOMELABCFG` seed ISOs. |

### 3. `roles/Infrastructure/`
Core host networking, container runtime, and DNS services.

| Role | Description |
| --- | --- |
| `NetworkValidation` | Validates global `domains` (`internal` & optional `external`) and every `networks` entry (CIDR math, non-overlapping ranges, no physical LAN or Kubernetes CIDR conflicts) and publishes `validated_networks`. |
| `Docker` | Installs Docker Engine and configures user group access across Debian, RedHat, and SUSE. |
| `SplitDNS` | Configures per-link `systemd-resolved` split-DNS on the host and patches Kubernetes CoreDNS to forward `~<domain>` queries to the internal DNS server. |

### 4. `roles/DBManagers/`
Database engines and database management clients.

| Role | Description |
| --- | --- |
| `PostgreSQL` | Generic, application-agnostic PostgreSQL installation with dynamic libvirt bridge/NIC binding and systemd startup ordering. |
| `pgAdmin` | Deploys pgAdmin 4 using object-like `pgadmin:` inventory overrides — supports `kubernetes` mode (`dpage/pgadmin4:latest` behind Cilium HTTPS Ingress at `https://pgadmin.<domain>` with `homelab-ca` TLS, persistent PVC, Keycloak OIDC SSO, and pre-registered HomeLab PostgreSQL servers) as well as native host `desktop`, `web`, or `both` packages. |

### 5. `roles/Kubernetes/`
Kubernetes control-plane bootstrap and cluster-wide infrastructure primitives.

| Role | Description |
| --- | --- |
| `Master` | Installs `containerd`, `kubelet`, `kubeadm`, and `kubectl`; disables swap; initializes the Kubernetes control plane bound to `bind_to_interface`; and honors `allow_running_pods`. |
| `CNICilium` | Installs Cilium CLI and deploys Cilium CNI with kube-proxy replacement and Cilium Ingress (automatically skipped when cluster `cni != "cilium"`). |
| `MetalLB` | Deploys MetalLB in L2 mode with its IP address pool derived from `networks.<net>.dhcp.load_balancers`. |
| `CertManager` | Deploys `cert-manager`, bootstraps the private `homelab-ca` `ClusterIssuer` (for `domains.internal`), optionally configures Let's Encrypt Cloudflare DNS-01 `ClusterIssuer`s (`letsencrypt-prod`, `letsencrypt-staging`) for `domains.external`, exports `/etc/kubernetes/homelab-root-ca.crt`, and installs the Root CA into host OS and Chrome trust stores. |
| `StorageClass` | Installs Rancher `local-path-provisioner` and marks it as the cluster's default `StorageClass`. |
| `Deploys` | Dynamic workload dispatcher that reads the target cluster's `deploys:` dictionary in `inventory.yml` and runs each declared application role in dependency order. |
| `ExternalGateway` | Hardened Option 2 internet exposure gateway for apps with `expose_to_internet: true`: Traefik v3 bound strictly to the physical LAN IP on TCP `443` (port `80` stays closed), Let's Encrypt wildcard TLS (`*.domains.external`), CrowdSec IPS + AppSec WAF, rate-limiting, optional global or per-app `ip_allowlist`, and automatic `oauth2-proxy` → Keycloak ForwardAuth for admin apps. |

### 6. `roles/KubernetesApps/`
Self-hosted platform applications deployed onto Kubernetes clusters via `deploys:`.

| Role | Description |
| --- | --- |
| `AWXOperator` | Deploys the AWX Operator into Kubernetes (invoked automatically before `AWX` by `Deploys`). |
| `AWX` | Provisions AWX's external PostgreSQL database and deploys AWX over HTTPS with Cilium Ingress and `homelab-ca` TLS. |
| `GitLabCEOmnibus` | Provisions GitLab's external PostgreSQL database and deploys GitLab CE Omnibus with HomeLab CA trust and HTTPS Ingress. |
| `Keycloak` | Provisions Keycloak's external PostgreSQL database, deploys Keycloak over HTTPS, creates the `homelab` realm, configures Active Directory LDAPS (`ldaps://...:636`) federation trusted via HomeLab Root CA, and exports OIDC client secrets. |
| `Backstage` | Provisions Backstage's external PostgreSQL database and deploys Red Hat Developer Hub (Backstage) with Keycloak OIDC + GitLab OAuth sign-in, RBAC Admin UI, and the Kubernetes plugin (read-only cluster RBAC + HomeLab component catalog). |
| `ArgoCD` | Deploys Argo CD v3.x with server-side apply, HomeLab CA trust, Keycloak OIDC SSO, Cilium HTTPS Ingress, and the matching `argocd` CLI. |
| `Crossplane` | Installs Helm and the `crossplane` CLI, syncs the HomeLab Root CA bundle for private registries, and deploys Crossplane via its official Helm chart with declarative provider/function/configuration package support. |
| `Kaniko` | Provisions a daemonless in-cluster Kaniko container image build environment (`kaniko` namespace, RBAC, persistent layer-cache PVC + optional warmer Job, HomeLab Root CA ConfigMap, registry auth Secret, and `/usr/local/bin/kaniko-build` helper CLI). |
| `Headlamp` | Deploys the Headlamp Kubernetes graphical web UI with automatic Keycloak OIDC SSO (plus `kube-apiserver` OIDC wiring and a fallback `headlamp-admin-token` Secret), HomeLab CA trust, and Cilium HTTPS Ingress (`https://headlamp.<domain>`). |
| `HubbleUI` | Enables Cilium Hubble Relay + Hubble UI and exposes the live visual pod/service network flow map over trusted Cilium HTTPS Ingress (`https://hubble.<domain>`). |
| `RomM` | Provisions RomM's external PostgreSQL database and deploys RomM (Folder Structure B, host game library mount, combined CA bundle, and Keycloak OIDC SSO). |

### 7. `roles/WindowsServer/`
Windows Server 2025 Domain Controller roles (uses `ansible.windows`, `community.windows`, and `microsoft.ad`).

| Role | Description |
| --- | --- |
| `ActiveDirectoryDomainServices` | Installs AD DS, promotes the server into an Active Directory forest/domain matching `all.vars.domains.internal`, and provisions a HomeLab CA-signed LDAPS (`TCP/636`) certificate from `cert-manager` with online NTDS reload. |
| `DNS` | Configures authoritative forward and reverse DNS zones, upstream forwarders (`networks.<net>.dns.secondary`), and the wildcard ingress A record (`*.<domain>` → `load_balancers.start`). |
| `DHCP` | Installs and authorizes the Windows DHCP Server role and configures the IPv4 scope, lease pool (`dhcp.pool`), default gateway, DNS server, and domain suffix from `networks`. |

---

## Building Container Images with Kaniko (`kaniko-build`)

The `Kaniko` role provisions a daemonless in-cluster image build environment in the `kaniko` namespace (`kaniko-builder` ServiceAccount/RBAC, a `20Gi` persistent layer-cache PVC at `/cache`, a `kaniko-ca-bundle` ConfigMap trusting `homelab-ca` for internal HTTPS Git/registries, a `kaniko-docker-config` registry credentials Secret, and the `/usr/local/bin/kaniko-build` CLI helper).

### Optional `inventory.yml` Overrides

```yaml
deploys:
  Kaniko:
    # Override defaults as needed (all fields optional; {} uses defaults)
    image: "gcr.io/kaniko-project/executor:v1.24.0"
    cache:
      enabled: true
      size: "20Gi"
      ttl: "168h"
      warm_images: []   # e.g. ["alpine:3.21", "python:3.13-slim"]
```

### Deploy & Usage Examples

```bash
# Deploy Kaniko onto Precision7550
ansible-playbook playbooks/RunRole.yml -K --ask-vault-pass \
  -e "target_hosts=DellPrecision7550" \
  -e "target_roles=Kaniko"

# Dry-run a Job manifest (inspect generated Kubernetes Job JSON without applying)
kaniko-build --context https://gitlab.quintellarosa.home/group/app.git --no-push --dry-run

# Build an image from GitLab without pushing (test Dockerfile + layer caching)
kaniko-build --context https://gitlab.quintellarosa.home/group/app.git --no-push

# Build and push to a container registry
kaniko-build --context https://gitlab.quintellarosa.home/group/app.git \
  --destination registry.example.com/app:v1.0
```

---

## Exposing Kubernetes Applications to the Internet (`ExternalGateway`)

Internal HomeLab services remain strictly bound to `*.{{ domains.internal }}` (`*.quintellarosa.home`) via Cilium Ingress and the private `homelab-ca` CA. Selective external internet exposure over `*.{{ domains.external }}` (`*.quintellarosa.com`) is handled by the **`ExternalGateway`** role alongside **`CertManager`**'s Let's Encrypt Cloudflare DNS-01 issuers.

### Defense-in-Depth Architecture

- **Port 443 only (`192.168.15.200:443`)**: Traefik v3 runs with `hostNetwork: true` and `dnsPolicy: ClusterFirstWithHostNet`, binding strictly to the host's physical LAN IP (`external_gateway.bind_ip`) on TCP `443` (port `80` stays closed, and `sniStrict: true` drops bare-IP scanners at the TLS handshake). Real external client IPs are preserved without SNAT.
- **Wildcard Let's Encrypt TLS (`*.quintellarosa.com`)**: Issued automatically by `cert-manager` via Cloudflare DNS-01 (`ClusterIssuer/letsencrypt-prod`), keeping individual app hostnames out of public Certificate Transparency logs.
- **CrowdSec IPS + AppSec WAF**: Tails Traefik's JSON access logs and enforces real-time IP bans and HTTP/CVE virtual patching via `crowdsec-bouncer-traefik-plugin`.
- **Automatic `oauth2-proxy` ForwardAuth (Keycloak SSO)**:
  - Admin/internal apps (`AWX`, `GitLab`, `Backstage`, `ArgoCD`, `Headlamp`, `HubbleUI`, `pgAdmin`) default to `require_edge_auth: true` — Traefik gates every request behind `oauth2-proxy` → `https://keycloak.<domains.external>` before traffic reaches the backend pod.
  - When `Keycloak` is exposed externally, `/admin` is blocked on the external route by default (`keycloak_block_external_admin: true`), exposing only `/realms/`, `/resources/`, and `/js/`.
  - Apps with their own multi-user public login (e.g., `RomM`) default to `require_edge_auth: false` so friends can log in with RomM accounts without needing Active Directory / Keycloak accounts.
- **Optional IP Allowlisting**: Leave `external_gateway.ip_allowlist: []` to allow access from anywhere, or add CIDRs globally (`external_gateway.ip_allowlist`) or per app (`external_ip_allowlist`).

### One-Time External Setup

1. **Cloudflare DNS (DNS-only / gray cloud)**:
   - Host `quintellarosa.com` DNS in Cloudflare and create two **DNS-only (Proxy OFF)** `A` records pointing to your fixed public IP: `@` (`quintellarosa.com`) and `*` (`*.quintellarosa.com`).
   - Create a Cloudflare **Custom API Token** with **`Zone` → `Read`** and **`DNS` → `Edit`** scoped to `quintellarosa.com` (set expiration to **No expiration**; optionally restrict **Client IP address filtering** to `<your-public-ip>/32`).
2. **Router Port-Forwarding**:
   - Forward **TCP `443`** → **`192.168.15.200:443`** (leave port `80` closed).
3. **Add secrets to `vault/vault.yml`**:
   ```bash
   ansible-vault edit vault/vault.yml
   ```
   ```yaml
   vault_letsencrypt_email: "you@quintellarosa.com"
   vault_cloudflare_api_token: "<your-cloudflare-api-token>"
   ```
4. **Provision Let's Encrypt issuers and `ExternalGateway`**:
   ```bash
   ansible-playbook playbooks/DellPrecision7550.yml -K --ask-vault-pass --tags "CertManager,ExternalGateway"
   ```

---

### Tutorial: Exposing a Kubernetes App (Example: AWX)

Every Kubernetes workload in [`inventory.yml`](inventory.yml) has an `expose_to_internet` flag (default `false`). Here is how to publish **AWX** at `https://awx.quintellarosa.com`:

#### Step 1: Enable `expose_to_internet` in `inventory.yml`
Because `AWX` is a protected admin app (`require_edge_auth: true` by default), `ExternalGateway` enforces Keycloak ForwardAuth (`oauth2-proxy`), which requires `Keycloak` to also be exposed externally. Edit [`inventory.yml`](inventory.yml):

```yaml
deploys:
  AWX:
    expose_to_internet: true
    # Optional overrides:
    # external_ip_allowlist: ["200.x.y.z/32"]   # restrict AWX to specific IP(s) only
    # require_edge_auth: true                   # default for admin apps
    postgresql:
      host: "{{ networks.lab01.gateway }}"
      port: 5432
      sslmode: "prefer"
      database: "awx"
      user: "awx"

  Keycloak:
    expose_to_internet: true                    # required once for oauth2-proxy edge SSO
    postgresql:
      host: "{{ networks.lab01.gateway }}"
      port: 5432
      sslmode: "prefer"
      database: "keycloak"
      user: "keycloak"
```

> **Tip:** Before exposing `Keycloak` to the internet, enable **mandatory TOTP/WebAuthn MFA** in Keycloak's `homelab` realm (`Authentication → Required Actions → Configure OTP`, set as Default Action) from your local LAN (`https://keycloak.quintellarosa.home/admin`).

#### Step 2: Apply the Configuration
The **first time** you toggle `Keycloak.expose_to_internet: true`, run both `Deploys` (so Keycloak switches to dual-domain mode) and `ExternalGateway`:

```bash
ansible-playbook playbooks/DellPrecision7550.yml -K --ask-vault-pass --tags "Deploys,ExternalGateway"
```

Once `Keycloak` is already exposed (or when exposing a standalone app like `RomM` where `require_edge_auth: false`), flipping `expose_to_internet: true` on **any other app** (`ArgoCD`, `Headlamp`, `HubbleUI`, `pgAdmin`, `Backstage`, `GitLab`) only requires re-running `ExternalGateway` (~5–10 seconds):

```bash
ansible-playbook playbooks/DellPrecision7550.yml -K --ask-vault-pass --tags "ExternalGateway"
```

#### Step 3: Access & Verify
1. Open **`https://awx.quintellarosa.com`** from any external browser.
2. Traefik checks IP allowlist + CrowdSec + rate limits, then redirects unauthenticated browsers through `https://auth.quintellarosa.com` (`oauth2-proxy`) → **`https://keycloak.quintellarosa.com`** (with MFA) → back to AWX.
3. Because the `oauth2-proxy` session cookie covers `.quintellarosa.com`, signing in once unlocks every other exposed protected app in the same browser session.

#### Step 4: Unexposing an App (or Restricting IPs)
- **Remove internet access immediately:** set `expose_to_internet: false` on `AWX` in [`inventory.yml`](inventory.yml) and run `--tags "ExternalGateway"`. If all apps are set to `false`, Traefik and `oauth2-proxy` automatically scale down to `0` replicas.
- **Inspect CrowdSec live metrics and active bans:**
  ```bash
  kubectl -n external-gateway exec deploy/crowdsec -- cscli metrics
  kubectl -n external-gateway exec deploy/crowdsec -- cscli decisions list
  ```

---

## Using This Repository with AWX

This repository works out of the box from **both your local CLI and AWX** without duplicating inventory or playbooks:

1. **Project**: Point an AWX Project to this Git repository. AWX automatically reads `ansible.cfg` (`roles_path`) and installs the Windows Galaxy collections listed in [`collections/requirements.yml`](collections/requirements.yml) during Project Sync.
2. **Inventory Source**: Create an AWX Inventory with a **Sourced from a Project** source pointing to [`inventory.yml`](inventory.yml).
   - Set `target_user: <your_username>` in AWX **Inventory Variables** (with *Overwrite variables* unchecked on the source) or in Job Template **Extra Vars** (always wins). If omitted, `target_user` falls back to `ansible_user` from the attached Machine Credential.
   - Because `inventory.yml` checks `awx_job_id is defined`, AWX automatically connects to `DellPrecision7550` over **SSH** (`192.168.1.1`) and drops the local `~/.ssh/id_ed25519` override on `WindowsDomainServices` so AWX **Machine Credentials** take over.
3. **Credentials & Handling Secrets Without `vault/vault.yml` in Public Git**:
   - **Linux Machine Credential**: SSH username (`quintellarosa`), SSH private key, and Privilege Escalation (`sudo`) password.
   - **Windows Machine Credential**: SSH username (`Administrator`) and SSH private key for `DomainController`.
   - **HomeLab Secrets (`vault_*` variables)** — because `vault/vault.yml` is gitignored and loaded **conditionally** by all playbooks, choose either pattern in AWX:
     - **Option A — AWX Custom Credential Type *(recommended when syncing from public GitHub)***:
       1. In AWX, go to **Administration → Credential Types → Add** (e.g., `HomeLab Vault Secrets`).
       2. Define secret fields for the `vault_*` keys you use (matching [`vault/vaultExample.yml`](vault/vaultExample.yml)) and inject them as `extra_vars`:
          ```yaml
          # Input Configuration
          fields:
            - id: vault_win_ad_safe_mode_password
              type: string
              label: AD DSRM Password
              secret: true
            - id: vault_vm_windows_admin_password
              type: string
              label: VM Windows Admin Password
              secret: true
            - id: vault_vm_linux_password
              type: string
              label: VM Linux Password
              secret: true
            - id: vault_keycloak_admin_password
              type: string
              label: Keycloak Admin Password
              secret: true
            - id: vault_keycloak_ad_bind_password
              type: string
              label: Keycloak AD Bind Password
              secret: true
            # Add any other vault_* keys needed by your Job Templates
          ```
          ```yaml
          # Injector Configuration
          extra_vars:
            vault_win_ad_safe_mode_password: '{{ vault_win_ad_safe_mode_password }}'
            vault_vm_windows_admin_password: '{{ vault_vm_windows_admin_password }}'
            vault_vm_linux_password: '{{ vault_vm_linux_password }}'
            vault_keycloak_admin_password: '{{ vault_keycloak_admin_password }}'
            vault_keycloak_ad_bind_password: '{{ vault_keycloak_ad_bind_password }}'
          ```
       3. Create a Credential of that type, enter the secrets once (encrypted in AWX's PostgreSQL database), and attach it to your Job Templates.
     - **Option B — Private Local GitLab Mirror + Ansible Vault Credential**:
       - Push a private copy of the repo (with encrypted `vault/vault.yml`) to your local GitLab (`https://gitlab.quintellarosa.home`), point your AWX Project there, and attach an **Ansible Vault Credential** to your Job Templates. Playbooks will detect `vault/vault.yml` automatically and decrypt it.
4. **Job Templates & Surveys**:
   - Run individual roles on `DellPrecision7550` or `DomainController` using **Job Tags** (`--tags`, e.g., `pgAdmin`, `KVM`, `DNS`).
   - Use [`playbooks/RunRole.yml`](playbooks/RunRole.yml) with an AWX **Survey** (`target_hosts`, `target_roles`, `run_become`) to run any role or role list on any host/group (such as `UbuntuServers` or `PostgreSQL`).
   - Use [`playbooks/BuildISOs.yml`](playbooks/BuildISOs.yml) with an AWX Survey for `manufacturer`, `product`, `family`, `version`, `architecture`, `edition`, and `force`, and [`playbooks/CreateVMs.yml`](playbooks/CreateVMs.yml) with a Survey for `kvm_vm_only`.
5. **Ubuntu 26.04 Servers & Desktops**:
   - Ubuntu 26.04 defaults `/usr/bin/sudo` to `sudo-rs`, which changes password prompts and breaks password-based Ansible/AWX `become`.
   - `ansible.cfg` sets `become_flags = -S -n` (compatible with both `sudo-rs` and classic `sudo`), [`ubuntu-autoinstall.yaml.j2`](roles/Virtualization/UnattendedISOImage/templates/ubuntu-autoinstall.yaml.j2) configures `NOPASSWD:ALL` and switches `/usr/bin/sudo` to `/usr/bin/sudo.ws`, and [`EssentialTools`](roles/Workstation/EssentialTools/tasks/main.yml) ensures classic `sudo` (`sudo.ws`) is installed and active on every Ubuntu 26+ host.
   - *Tip for manually installed Ubuntu 26.04 Servers (not built from our unattended ISO):* either enable `NOPASSWD:ALL` or install `sudo` (`sudo apt install sudo && sudo update-alternatives --set sudo /usr/bin/sudo.ws`) before running passworded `become` from AWX.
