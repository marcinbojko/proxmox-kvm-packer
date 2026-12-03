# Changelog

## Version 1.2.2

- [BREAKING_CHANGE] AlmaLinux, Oracle Linux, Rocky Linux, openSUSE Leap and Debian 12/13 templates use a `scsi` OS disk instead of `virtio` (Ubuntu and Windows are unchanged):
  - inside a new template the OS disk is `/dev/sda` instead of `/dev/vda`, and in Proxmox it sits on slot `scsi0` instead of `virtio0`
  - change everything that names the old device or slot: cloud-init snippets, scripts, monitoring, and commands such as `qm resize <vmid> virtio0 +20G` (now `scsi0`)
  - templates and VMs built with an earlier version keep their `virtio` disk
- [BREAKING_CHANGE] AlmaLinux, Oracle Linux and Rocky Linux Proxmox kickstarts install only onto the disk on Proxmox slot `scsi0`:
  - a variable pack whose `disks` block has any `type` other than `"scsi"` (`"virtio"`, `"sata"`, `"ide"`) stops in the installer, because the disk is not found
  - set `type = "scsi"` in your own copies of the variable packs
- [BREAKING_CHANGE] New partition layout on AlmaLinux, Oracle Linux, Rocky Linux, openSUSE Leap and Debian 12/13 - a separate `/var/log` of 20 GiB, and `/` as the last partition:
  - `/var/log` is mounted with `nodev,nosuid,noexec`, so nothing can be executed from it
  - the partition number of `/` changed; read it with `findmnt -no SOURCE /` instead of hardcoding it
  - Debian and openSUSE Leap: swap now sits before `/` and is 8 GiB (openSUSE Leap had 2 GiB)
  - BIOS builds of AlmaLinux, Oracle Linux and Rocky Linux 8/9 use an MBR partition table and now have five partitions, so `/` is a logical partition inside an extended partition; growing `/` after a disk resize needs the extended partition grown first. The UEFI builds (GPT) are not affected
- [BREAKING_CHANGE] OS disk size raised from `50G` to `80G` in all 42 AlmaLinux, Oracle Linux, Rocky Linux, openSUSE Leap and Debian variable packs:
  - every template and every full clone is provisioned 30G larger; check the free space on the target storage pool
  - the `disk_size` default in `proxmox_rhel.pkr.hcl`, `proxmox_rhel_blank.pkr.hcl`, `proxmox_sles.pkr.hcl` and `proxmox_debian.pkr.hcl` is `80G` as well; every shipped variable pack sets its own size, so the default only applies to a pack without a `disks` block
  - a variable pack that keeps `50G` still builds, with about 20G left for `/`
- [BREAKING_CHANGE] `docker_prepare` in `provision_rhel.yaml` creates a different storage layout:
  - before: one ext4 partition labelled `docker`, mounted on `/var/lib/docker` by UUID and using the whole extra disk
  - now: LVM volume group `vg_docker` with `/dev/vg_docker/containerd` on `/var/lib/containerd` (30%) and `/dev/vg_docker/dockerdata` on `/var/lib/docker` (the rest)
  - the `docker` file system label is gone, and `/var/lib/docker` gets about 70% of the disk instead of all of it; set `docker_volumes` to a single entry with `size: 100%FREE` to keep one volume (example in the README)
- [BREAKING_CHANGE] `config.pkr.hcl` requires newer Packer plugins - run `packer init -upgrade config.pkr.hcl` before the first build; Packer refuses to build while an installed plugin is older than its new minimum:
  - `proxmox` was pinned to `= 1.2.1`, now `>= 1.2.4`
  - `qemu` from `>= 1.0.9` to `>= 1.1.7`, `alicloud` from `>= 1.1.0` to `>= 1.2.0`, `windows-update` from `>= 0.14.1` to `>= 0.18.5`
  - `ansible` from `~> 1` to `>= 1.1.6`, `vagrant` from `~> 1` to `>= 1.1.7`
- [BREAKING_CHANGE] `proxmox_rhel.pkr.hcl` no longer installs `cloud-init` and `cloud-utils-growpart` with `dnf` after Ansible; a custom kickstart must list both packages in `%packages`
- [PROXMOX] Rocky Linux 9.8 Docker template - new variable packs `variables_rockylinux98_docker.pkvars.hcl` and `variables_rockylinux98_docker_uefi.pkvars.hcl` (`80G` OS disk plus a `140G` Docker disk, templates `rockylinux9.8.docker[.uefi]`, tag `docker`)
- [PROXMOX] Rocky Linux 10.2 Docker template - new variable packs `variables_rockylinux102_docker.pkvars.hcl` and `variables_rockylinux102_docker_uefi.pkvars.hcl` (same disks as the 9.8 one, templates `rockylinux10.2.docker[.uefi]`, tag `docker`)
- [EXTRA] AlmaLinux, Oracle Linux and Rocky Linux Proxmox kickstarts install only onto the OS disk (`ignoredisk --only-use=disk/by-id/scsi-0QEMU_QEMU_HARDDISK_drive-scsi0`), so an extra disk such as the Docker disk stays untouched; the Docker templates use the regular `ks.cfg`
- [PROXMOX] `proxmox_rhel.pkr.hcl` - new optional `extra_disks` variable (default empty) to attach additional disks after the OS disk
- [ANSIBLE] Reworked the `docker_prepare` block in `provision_rhel.yaml`:
  - the extra device gets one LVM partition with volume group `vg_docker`, split 30:70 into `containerd` (`/var/lib/containerd`) and `dockerdata` (`/var/lib/docker`), both ext4
  - names and sizes come from the new `docker_vg_name` and `docker_volumes` variables
  - a missing device now fails the build instead of being skipped
- [PROXMOX] [KVM] Extended the cloud-init step of the `rhel` builds with cleanup, so clones no longer inherit the build machine's DNS servers or share one machine-id or SSH host keys:
  - `cloud-init clean --logs --seed` (now also in the KVM build, which lacked it)
  - removes NetworkManager connection profiles, `/etc/resolv.conf`, `ifcfg-e*` scripts and DHCP leases
  - empties `/etc/machine-id` and deletes the SSH host keys
- [EXTRA] Debian 12/13 preseeds (BIOS and UEFI) - replaced the built-in `atomic` partition recipe (swap after `/`) with a custom `root-last` recipe, so cloud-init `growpart` can grow `/` after a Proxmox disk resize:
  - EFI 512M (UEFI only), swap 8 GiB, separate `/var/log` 20 GiB (`nodev,nosuid,noexec`), `/` last and filling the disk
  - sizes are given in decimal MB (`8590`, `21475`) because partman does not count in MiB
- [PROXMOX] Debian 12/13 - OS disk increased from `50G` to `80G` to make room for the `/var/log` partition
- [PROXMOX] Debian 12/13 - switched the OS disk from `virtio` (VirtIO Block, `/dev/vda`) to `scsi` (VirtIO SCSI, `/dev/sda`) in the variable packs and the `proxmox_debian.pkr.hcl` default; BIOS preseeds now install GRUB with `grub-installer/bootdev string default` instead of the hardcoded `/dev/vda`
- [PROXMOX] Debian 12/13 - end-of-build cleanup, so clones no longer share a machine-id, DHCP identity or SSH host keys:
  - empties `/etc/machine-id` (each clone gets a new one from its Proxmox SMBIOS UUID) and removes `/var/lib/dbus/machine-id`
  - removes DHCP client state (`/var/lib/dhcpcd/*` - DUID and IPv6 secret, `/var/lib/dhcp/*.leases`)
  - Debian 13: SSH host keys are no longer generated during the build - a drop-in makes `sshd-keygen.service` run on every boot (not only on first boot) and create missing keys, also on clones without a cloud-init drive
  - Debian 12 keeps `ssh-keygen -A` at build time
- [EXTRA] Debian `cloud.cfg` - added `apt: preserve_sources_list: true`; without a mirror set, cloud-init replaced the preseed's Debian sources with Ubuntu mirrors on first boot and `apt-get update` failed on every clone
- [PROXMOX] AlmaLinux, Oracle Linux, Rocky Linux and openSUSE Leap - switched all disks from `virtio` (VirtIO Block, `/dev/vda`) to `scsi` (VirtIO SCSI, `/dev/sda`) in every variable pack and in the defaults of `proxmox_rhel.pkr.hcl`, `proxmox_rhel_blank.pkr.hcl` and `proxmox_sles.pkr.hcl`
- [ANSIBLE] `docker_prepare` - `extra_device` now takes a kernel name (`sdb`) or a path relative to `/dev` (`disk/by-id/...`); the playbook resolves it to the real device before partitioning and names the partition correctly for NVMe (`p1`); the Docker pack passes the by-id name of Proxmox slot `scsi1`
- [EXTRA] AlmaLinux, Oracle Linux and Rocky Linux 8/9/10 kickstarts (`ks.cfg`, `ks-lvm.cfg`) - separate `/var/log` 20 GiB (`ext4`, `nodev,nosuid,noexec`; a logical volume in `ks-lvm.cfg`); `/` stays the growing, last partition
- [EXTRA] openSUSE Leap 15 AutoYaST (BIOS and UEFI):
  - partitions reordered so `/` is last and takes the rest of the disk (swap used to be last, and the BIOS profile gave `/` a fixed 47.5 GiB)
  - new `/var/log` 20 GiB partition (`ext4`, `nodev,nosuid,noexec`)
  - swap increased from 2 GiB to 8 GiB, matching the other templates
  - BIOS profile defines the BIOS boot partition explicitly as the first partition
- [PROXMOX] AlmaLinux, Oracle Linux, Rocky Linux and openSUSE Leap - OS disk increased from `50G` to `80G` for the `/var/log` partition
- [PROXMOX] [KVM] Bumped Packer plugin minimums in `config.pkr.hcl` to the current releases: `proxmox` 1.2.4, `qemu` 1.1.7, `alicloud` 1.2.0, `ansible` 1.1.6, `vagrant` 1.1.7, `windows-update` 0.18.5
- [PROXMOX] [KVM] All Linux builds (`rhel`, `debian`, `ubuntu`, `sles` and the KVM `rhel` build) enable `fstrim.timer`, so guests trim unused blocks weekly and freed space goes back to thin-provisioned storage (the Packer plugin cannot set the Proxmox `fstrim_cloned_disks` agent option)
- [ANSIBLE] `provision_rhel.yaml` - new `disable_kdump` block (default `true`), run after all package and kernel updates:
  - disables `kdump.service`, sets `auto_reset_crashkernel no` and removes `crashkernel=` from all kernels
  - the package groups pull in `kdump-utils` (EL10) after the installer's `com_redhat_kdump --disable`, so templates booted with kdump armed, 256 MB of RAM reserved and about 23 s added to every boot
- [ANSIBLE] `provision_rhel.yaml` - sets `max_parallel_downloads=10` in `/etc/dnf/dnf.conf` (new `dnf_max_parallel_downloads` variable) before any package task; dnf downloads 3 packages at a time by default, which slowed down the full update
- [EXTRA] AlmaLinux, Oracle Linux and Rocky Linux kickstarts install `cloud-init` and `cloud-utils-growpart` from the DVD; `proxmox_rhel.pkr.hcl` no longer runs a separate network `dnf install` for them after Ansible
- [PROXMOX] `proxmox_rhel.pkr.hcl` - enables the Ansible `ansible.posix.profile_tasks` callback, so the build output shows how long every provisioning task took
- [README] Documented the Docker template layout, the disk layout of the RHEL-family and Debian templates (including how to grow `/`), and the template cleanup - what the build removes and what every clone recreates on first boot
- [README] Added an `Upgrading from 1.2.1 or older` section with before/after examples for the breaking changes, examples for growing `/`, for `extra_disks` and `docker_volumes`, and a table of the new Ansible variables; the Docker version identifiers are now in the supported-versions table

## Version 1.2.1

- [PROXMOX] Optional cloud-init drive attachment - new `cloud_init` and `cloud_init_storage_pool` variables (default `false`/`local`) in the `rhel`, `debian` and `ubuntu` templates; when enabled, the finished template gets an empty cloud-init drive ready for cloning
- [PROXMOX] `proxmox_generic.sh` - new `-C true|false` flag (default `false`) to toggle the cloud-init drive; validates the value, rejects unsupported families (`sles`, `windows`) with a clear error, and passes the override after all `--var-file` arguments so the command line always wins
- [PROXMOX] Added `cloud-init clean --logs --seed` to the `rhel` and `ubuntu` builds so clones always run a full first-boot cloud-init pass (`debian` already had it)
- [EXTRA] Kickstarts for AlmaLinux/Oracle Linux/Rocky Linux 9 and 10 (all hypervisor variants) - added DVD-available baseline packages: `rsyslog`, `zip`, `unzip`, `tcpdump`, `lsof`, `bind-utils`, `net-tools`, `iperf3`
- [EXTRA] Debian 12/13 preseeds (BIOS and UEFI) - added `rsyslog`, `iperf3`, `bat`, `btop`, `duf`, `glances`, `ioping`, `nload` to the `late_command` package install
- [EXTRA] Removed `ssh_pwauth` from the generic cloud-init `cloud.cfg` files (`rhel`, `debian`, `ubuntu`, `suse`) so cloud-init no longer writes an `sshd_config.d` drop-in on first boot; `oci`/`alicloud` configs keep password auth disabled
- [ANSIBLE] `provision_{alma,oracle,rocky}{9,10}_variables.yml` - added EPEL extras `bat`, `btop`, `duf`, `glances`, `ioping`, `nload` (`glances` commented out on the 10.x files - not yet available in EPEL 10)
- [README] Documented `proxmox_generic.sh` parameters (including the new `-C` flag) and added a `Cloud-init drive` section covering storage pools, retrofitting existing templates with `qm set`, and `cicustom` snippet deployment
- [README] Replaced the 104-row per-version command table with two explained usage examples and a compact supported-versions table

## Version 1.2.0

- [BREAKING_CHANGE] Removed `Webmin` from all Linux provisioning - installation block, repository, package, service, and firewall rich-rules are gone; provisioned images no longer ship Webmin
- [ANSIBLE] Replaced `neofetch` with `fastfetch` for system information in the MOTD across all RHEL-family and Ubuntu provisioning
- [ANSIBLE] Disabled `Cockpit` by default and removed its associated service configuration and package dependencies
- [ANSIBLE] Cleaned up unneeded packages from base OS installations across distributions
- [ANSIBLE] Reordered the `create_motd` condition so `r_install_fastfetch_package is defined` is checked before `is success`, preventing failures when fastfetch installation is skipped
- [EXTRA] Added `fastfetch.jsonc` configs for Ubuntu (`extra/files/ubuntu/shared/`) and gen2-linux (`extra/files/gen2-linux/`)
- [EXTRA] Added `prepare_fastfetch.sh` bootstrap (repo install with a pinned upstream `.deb` fallback for older releases); removed legacy `prepare_neofetch.sh`
- [EXTRA] Made fastfetch optional in `motd.sh` - guarded the invocation with binary and config existence checks so logins no longer emit command-not-found errors
- [EXTRA] `prepare_fastfetch.sh` now fails the build (exit 1 to stderr) when fastfetch cannot be installed instead of silently continuing with a broken MOTD
- [EXTRA] Fixed the Ubuntu fastfetch logo source to `ubuntu_small` (was using a RHEL variant)
- [PROXMOX] Reworked `proxmox_ubuntu.pkr.hcl` provisioning to align with the fastfetch/streamlined base image changes
- [README] Split status badges onto separate lines for readability and to satisfy line-length linting

## Version 1.1.9

- [PROXMOX] AlmaLinux, Oracle Linux and Rocky Linux 9.8 Support - Added variable packs for the new minor releases (BIOS and UEFI)
- [PROXMOX] RHEL 10 family Support - Added variable packs (BIOS and UEFI) for:
  - AlmaLinux 10, 10.1, 10.2
  - Oracle Linux 10, 10.1
  - Rocky Linux 10, 10.1, 10.2
- [EXTRA] Added kickstart configs for AlmaLinux 10 (`extra/files/almalinux/10/proxmox/ks.cfg`) and Oracle Linux 10 (`extra/files/oraclelinux/10/proxmox/ks.cfg`)
- [ANSIBLE] Added variable files (`variables/{almalinux,oraclelinux,rockylinux}10.yml`) and provisioning playbooks (`provision_alma10_variables.yml`, `provision_oracle10_variables.yml`) for the RHEL 10 family
- [EXTRA] Fixed the `services --enabled` directive to use comma-separated values instead of spaces in AlmaLinux 10, Oracle Linux 10, and Rocky Linux 10 kickstarts - space-separated values are invalid and prevented `chronyd`, `sshd`, and `NetworkManager` from being enabled during install
- [README] Added AlmaLinux, Oracle Linux and Rocky Linux 9.8 and RHEL 10 family usage examples to the Proxmox command table

## Version 1.1.8

- [EXTRA] Debian 13 - Added preseed.cfg for BIOS (`extra/files/debian/13/proxmox/`) and UEFI (`extra/files/debian/13/proxmox-uefi/`) with full network mirror setup in late_command
- [EXTRA] Debian 13 - Added cloud-init `cloud.cfg` (`extra/files/cloud-init/debian/generic/`)
- [EXTRA] Fixed stale `#version=RHEL8` header in `oraclelinux/9/proxmox/ks-lvm.cfg` - updated to `RHEL9`
- [EXTRA] Consolidated multiple `services --enabled` directives into single directive in `oraclelinux/9/proxmox/ks-lvm.cfg` and `rockylinux/10/proxmox/ks.cfg`
- [EXTRA] Simplified Debian preseed sshd_config sed commands to single idempotent regex per directive
- [PROXMOX] Debian 13 (Trixie) Support - Added raw Packer template (`proxmox_debian.pkr.hcl`) with preseed-based automated install for BIOS and UEFI
- [PROXMOX] Debian 13 - Added variable packs `variables_debian13.pkvars.hcl` and `variables_debian13_uefi.pkvars.hcl`
- [PROXMOX] AlmaLinux, Oracle Linux and Rocky Linux 9.7 Support - Added variable packs for new minor releases (BIOS and UEFI)
- [PROXMOX] Fixed deprecated `iso_file` and `unmount_iso` fields in `proxmox_ubuntu.pkr.hcl` and `proxmox_sles.pkr.hcl` - replaced with `boot_iso` block
- [PROXMOX] Fixed unbracketed `esc` token in `boot_command` across all BIOS pkvars (AlmaLinux, Oracle Linux, Rocky Linux 8.x/9.x)
- [PROXMOX] Fixed `pre_enrolled_keys` and `use_efi` string literals to proper booleans in all UEFI pkvars files
- [PROXMOX] Wired `unmount_iso` through `boot_iso` blocks in `proxmox_debian.pkr.hcl`, `proxmox_sles.pkr.hcl`, and `proxmox_ubuntu.pkr.hcl`
- [PROXMOX] Wired `insecure_skip_tls_verify` through source blocks in `proxmox_debian.pkr.hcl`
- [PROXMOX] Added missing `vlan_tag` to BIOS `network_adapters` block in `proxmox_ubuntu.pkr.hcl`
- [README] Added Debian 13 entries to Proxmox command table
- [README] Added 9.7 entries for AlmaLinux, Oracle Linux and Rocky Linux in Proxmox and KVM tables
- [README] Fixed Rocky Linux 9.5 and 9.6 version identifier typos in KVM table

## Version 1.1.7

- [PROXMOX] fixed provider change for Windows machines, now default VLAN is set to be empty if not specified
- [PROXMOX] added support for `Windows Server 2025 Standard`
- [PROXMOX] added support for `Windows Server 2025 Datacenter`

## Version 1.1.6

- [BREAKING_CHANGE] - Removed individual `.sh` files in favor of `kvm_generic.sh` script. This script is now used for all Proxmox templates. Detailed usage with all options can be found in the `README.md` file.
- [PROXMOX] AlmaLinux, Oracle Linux and Rocky 9.6 Support - Added comprehensive support for new Linux distributions
- [ANSIBLE] Enhanced Error Handling - Implemented robust error handling for RHEL provisioning and service installations
- [PROXMOX] UEFI Support Enhancement - Updated distribution templates with improved UEFI support
- [PIPELINE] Manual Workflow Trigger - Added capability to manually trigger workflows
- [KVM] AlmaLinux, Oracle Linux and Rocky 9.6 Support - Added comprehensive support for new Linux distributions
- [KVM] Enhanced Error Handling - Implemented robust error handling for RHEL provisioning and service installations
- [README] README Improvements - Updated README with better table formatting and removed deprecated OS-specific scripts
- [README] Formatting Fixes - Improved formatting consistency across documentation
- [ANSIBLE] Module Refactoring - Replaced command module with shell module for better reliability
- [PIPELINE] Linting Improvements - Fixed various linting issues including file permissions, YAML consistency, and validation patterns
- [EXTRA] ISO URL Updates - Corrected Rocky Linux ISO URLs for versions 9.4 and 9.5 with updated download locations
- [EXTRA] Parameter Validation - Fixed parameter validation and cloud path assignment logic

## Version 1.1.5

- [BREAKING_CHANGE] - Removed indivudial `.sh` files in favor of `proxmox_generic.sh` script. This script is now used for all Proxmox templates. Detailed usage with all options can be found in the `README.md` file.
- [FEATURE] - added EFI boot support for Proxmox. Every variable pack now has a new variable `use_efi` that can be set to `true` or `false`. If set to `true`, the template will be created with EFI boot support. If set to `false`, the template will be created with BIOS boot support. The default value is `false`.
  - [PROXMOX] - added support for EFI boot for `RockyLinux`
  - [PROXMOX] - added support for EFI boot for `AlmaLinux`
  - [PROXMOX] - added support for EFI boot for `OracleLinux`
  - [PROXMOX] - added support for EFI boot for `OpenSuse Leap`
  - [PROXMOX] - added support for EFI boot for `Ubuntu`
  - [PROXMOX] - added support for EFI boot for `Windows 2019`
  - [PROXMOX] - added support for EFI boot for `Windows 2022`
- [ANSIBLE] - added added section `gpgkey` to playbook, for easy GPG key installation before any repository operations are initiated. This is useful for systems that changed their GPG keys. The format is as follows:

  ```yaml
  gpgkey:
    - url: "https://example.com/key.gpg"
      state: present|absent
  ```

- [ANSIBLE] - changed playbook version to 20240612
- [ORACLE] - fixed `ks.cfg` for version 8 using LVM instead of plain disks.
- [PROXMOX] - added support for `OpenSuse Leap 15.6`

## Version 1.1.4

- [PROXMOX] - added support `Oracle Linux 8.10`
- [PROXMOX] - added support `Rocky Linux 8.10`
- [PROXMOX] - added support `Alma Linux 8.10`
- [KVM] - added support `Oracle Linux 8.10`
- [KVM] - added support `Rocky Linux 8.10`
- [KVM] - added support `Alma Linux 8.10`

## Version 1.1.3

- [PROXMOX] - added support for Ubuntu 24.04

## Version 1.1.2

- [ANSIBLE] - change playbook version to 202400404
- [ANSIBLE] - removed `systemd.unified_cgroup_hierarchy` for RHEL and clones above 8 as this is set by default in OS
- [EXTRA] - fixed wrong version in unnatended file for Windows 219
- [PROXMOX] - fixed versions in template files for Windows 2022
- [PROXMOX] - added support for `AlmaLinux 9.4`
- [PROXMOX] - added support for `Oracle Linux 9.4`
- [PROXMOX] - added support for `Rocky Linux 9.4`
- [KVM] - added support for `AlmaLinux 9.4`
- [KVM] - added support for `Oracle Linux 9.4`
- [KVM] - added support for `Rocky Linux 9.4`
- [README] - added information about default credentials used

## Version 1.1.1

- [ANSIBLE] small changes for oracle 9 epel package name
- [PACKER] added `"--scp-extra-args", "'-O'"` option to /proxmoxm/variables\_\*.pkvars.hcl` files
  - [EXAMPLE] `ansible_extra_args        = ["-e", "@extra/playbooks/provision_rocky9_variables.yml", "-e", "@variables/rockylinux9.yml","--scp-extra-args", "'-O'"]`

## Version 1.1.0

- [ANSIBLE] - permanent removal variables from playbook

  - install_zabbix: false # install Zabbix-agent
  - install_zabbix_as_root: false # install Zabbix-agent as root
  - install_puppet: true # Install Puppet
  - install_kubernetes_workaround: false # add `cgroup.memory=nokmem` to grub

- [ANSIBLE] - introduced new variables

  - `install_kernel_parameters` (default: `true`) - install kernel parameters

    - default content:

    ```yaml
      kernel_parameters:
        - key: "fsck.repair"
        value: "yes"
        state: present
        - key: "systemd.unified_cgroup_hierarchy"
        value: "1"
        state: present
    ```

- [PACKER] - added version 1.10.0 support

## Version 1.0.9

- [KVM] added `Rocky Linux 8.9` KVM template
- [KVM] added `Rocky Linux 9.3` KVM template
- [KVM] added `Alma Linux 8.9` KVM template
- [KVM] added `Alma Linux 9.3` KVM template
- [KVM] added `Oracle Linux 8.9` KVM template
- [KVM] added `Oracle Linux 9.3` KVM template
- [PROXMOX] added `Rocky Linux 8.9`
- [PROXMOX] added `Alma Linux 8.9`
- [PROXMOX] added `Oracle Linux 8.9`

## Version 1.0.8

- [PROXMOX] added `Rocky Linux 9.3`
- [PROXMOX] added `Alma Linux 9.3`
- [PROXMOX] added `Oracle Linux 9.3`

## Version 1.0.7

- fixes and tyding up for `extras` folder structure changes

## Version 1.0.6

- [KVM] added `Alma Linux 8.7` KVM template
- [KVM] added `Alma Linux 8.8` KVM template
- [KVM] added `Alma Linux 9.0` KVM template
- [KVM] added `Alma Linux 9.1` KVM template
- [KVM] added `Alma Linux 9.2` KVM template

## Version 1.0.5

- [KVM] added `Oracle Linux 8.6` KVM template
- [KVM] added `Oracle Linux 8.7` KVM template
- [KVM] added `Oracle Linux 8.8` KVM template
- [KVM] added `Oracle Linux 9.0` KVM template
- [KVM] added `Oracle Linux 9.1` KVM template
- [KVM] added `Oracle Linux 9.2` KVM template
- [KVM] added `Rocky Linux 9.0` KVM template
- [KVM] added `Rocky Linux 9.1` KVM template

## Version 1.0.4

- KVM build are GA. Supported cloud-init configs are:
  - `generic` for on-premises or no cloud-specific environment
  - `oci` for Oracle Cloud Infrastructure
  - `alicloud` for Alibaba Cloud
- added `Rocky Linux 8.7` KVM template
- added `Rocky Linux 8.8` KVM template
- added `Rocky Linux 9.2` KVM template

## Version 1.0.3

- added `Microsoft Windows 2019 Standard` Proxmox template
- added `Microsoft Windows 2019 Datacenter` Proxmox template
- [BREAKING_CHANGE] - reorganize folders under `extra` sections

## Version 1.0.2

- [BREAKING_CHANGE] - reorganize folders under `extra` sections
  Instead of separating by hypervisors, the primary folder structure is being built by OS as a primary key. Second-level folders are hypervisors. This will allow for easier maintenance and better readability.
- added `OpenSuse Leap 15.5` Proxmox template
  The template is very basic and needs more work with customization.

## Version 1.0.1

- added `Ubuntu 22.04 HWE kernel` Proxmox template

## Version 1.0.0 - Initial commit
