# ansible-workstation

Ansible playbook that turns a fresh Fedora install into my AI + gaming workstation:
NVIDIA driver for two GPUs (RTX 5060 Ti 16 GB + RTX 3060 Ti 8 GB), Steam, LM Studio, desktop apps,
snapshots and my dotfiles. A reinstall is: install Fedora, turn on SSH, run this.

The 2020 Fedora 33 version is kept in [`legacy/`](legacy/) for reference.

## Use

On the control machine (needs ansible-core 2.15 or newer for the `dnf5` module):

```bash
ansible-galaxy collection install -r requirements.yml
```

```bash
cp inventory/hosts.example.yml inventory/hosts.yml
```

Then put the machine's IP and user in `inventory/hosts.yml` (gitignored) and review
`inventory/group_vars/ai_gaming.yml`. Per-machine settings (disks, backup to restore) go in
`inventory/host_vars/<host>.yml`, also gitignored; see `inventory/host_vars.example.yml`.

```bash
ansible-playbook site.yml -K --check --diff
```

Dry run: shows what would change. Some tasks depend on packages earlier tasks install,
so the dry run reports a few errors on a fresh machine; that's expected.

```bash
ansible-playbook site.yml -K
```

Real run. `-K` asks for your sudo password. Run one part with `--tags nvidia`, `--tags apps`, etc.

## Roles

| Role | What it does |
|---|---|
| `base` | hostname (`base_hostname`), dnf keeps 3 kernels, full update, htop/btop/nvtop, gh and other tools, timezone, time sources (`base_ntp_servers`/`base_ntp_pools`, `--tags time`) with the hardware clock in UTC, SSH key, key-only SSH |
| `storage` | Mounts extra disks at fixed paths via fstab (`storage_mounts`, with `nofail`); makes model folders their own btrfs subvolumes (`storage_subvolumes`) so snapshots don't keep deleted models |
| `repos` | RPM Fusion (free + nonfree), VS Code and Google Chrome repos, unfiltered Flathub |
| `nvidia` | RPM Fusion `akmod-nvidia` built with the **open** kernel modules (required for RTX 50-series), checks the module, optional reboot, lists GPUs with `nvidia-smi` |
| `snapper` | btrfs snapshots of `/` and `/home` with timeline cleanup, plus a pre/post snapshot of `/` around every dnf transaction (replaces Bazzite's rollback) |
| `network` | Intel NIC drop workarounds, off by default: EEE off per interface, extra kernel args such as `pcie_aspm=off` |
| `apps` | VS Code and Chrome (repos), Discord, Spotify, StreamController and other Flathub apps; lists wanted apps that don't have an install source yet |
| `hardening` | Closes Fedora Workstation's open 1025–65535 port ranges (only named services stay open), turns off LLMNR, disables ModemManager/stratisd, weekly SSD TRIM |
| `zram` | zstd-compressed zram swap and swap tuning for it (takes effect after a reboot) |
| `updates` | dnf5-automatic: security updates installed unattended, never reboots |
| `gaming` | Steam, gamescope, MangoHud, gamemode; `~/.config/gamemode.ini` frees VRAM when a game starts (unloads LM Studio models, stops Ollama) and switches to the performance power profile |
| `lmstudio` | LM Studio AppImage + menu entry; firewall rule opening the server port to the LAN only when `lmstudio_server_lan: true` |
| `siliconjesus.srvsurveyxp.srvsurvey` | Optional (`srvsurvey_enabled`): [SrvSurvey-XP](https://github.com/Fenris159/SrvSurvey) Elite Dangerous companion, from its own collection [SrvSurveyXP-ansible](https://github.com/siliconjesus/SrvSurveyXP-ansible) (pinned in `requirements.yml`). Installs the AppImage in `~/Applications/SrvSurvey` once, then the app updates itself |
| `siliconjesus.tmog.tmog` | [Task Manager TMOG](https://tmog.org/) (`tmog_enabled`, on by default), from its own collection [tmog-ansible](https://github.com/siliconjesus/tmog-ansible) (pinned in `requirements.yml`). Installs the AppImage in `~/Applications/TMOG` once from TMOG's release manifest (SHA-256 checked), then the app updates itself. Optional power and SMBIOS read grants: `tmog_grant_power_read`, `tmog_grant_dmi_read` |
| `comfyui` | Optional (`comfyui_enabled`): ComfyUI from git in a uv virtualenv (Fedora's Python 3.13 package, PyTorch cu130 wheels for both cards), the built-in ComfyUI-Manager, data in `~/ComfyUI-Shared` (models, input, output, custom nodes); `~/.local/bin/comfyui` launcher, `comfyui-gen "prompt"` CLI that renders an image with Z-Image Turbo through the API; downloads the Z-Image Turbo models (~20 GB, sha256-checked; `comfyui_models`, off with `comfyui_download_models: false`), `comfyui` user service on **localhost:8188** (not started at login unless `comfyui_autostart`), menu entry; LAN access only with `comfyui_lan: true` |
| `restore` | Once only: unpacks chosen folders from an old home-folder tarball into `~` without overwriting, and others (like `.config`) into `~/restored-from-backup` to pick from |
| `dotfiles` | Clones [rcfiles](https://github.com/siliconjesus/rcfiles) and links `.bashrc`, `.vimrc`, `.inputrc`, git config and the Claude Code status line script (old files saved as `*.pre-ansible`); copies Claude Code's `settings.json` (old one kept as a timestamped backup) |
| `containers` | Optional (`containers_enabled`): podman + NVIDIA Container Toolkit with CDI, for CUDA tools outside LM Studio. The CDI spec is regenerated at boot and after driver updates; `--tags verify` checks that a rootless container sees the GPUs |
| `ollama` | Optional (`ollama_enabled`, needs `containers_enabled`): Ollama as a rootless podman quadlet on **localhost:11434**, models in `~/models/ollama`, `~/.local/bin/ollama` wrapper for the CLI |
| `research_lab` | Optional (`research_lab_enabled`): KVM/libvirt, a `research-isolated` network (VM-to-VM only, no host address), no-CoW subvolume for VM disks, `/srv/samples` as a subvolume mounted `noexec,nosuid,nodev` |

## Manual steps (need someone at the machine)

- **BIOS:** update it; turn on Resizable BAR and Above 4G Decoding.
- **Secure Boot:** if it's on, the NVIDIA module only loads after you enroll the akmods key once:
  `sudo mokutil --import /etc/pki/akmods/certs/public_key.der`, reboot, and confirm the
  enrollment in the blue MOK screen.
- **LM Studio:** launch it once, update the CUDA runtime (My Models → Runtime), then run
  `~/.lmstudio/bin/lms bootstrap` to get the `lms` CLI.
- **Monitors** go on the RTX 5060 Ti; games then render on it.
- **Steam:** re-add the libraries on the extra disks (Settings → Storage).
- **Browser profiles** restored from a Flatpak install sit in `~/.var/app/`; the repo versions of
  Chrome and VS Code don't read them, so sign in to sync or copy the profile across.

## Running it on the machine itself

To run without a control machine, use a local connection in `inventory/hosts.yml`:

```yaml
all:
  children:
    ai_gaming:
      hosts:
        mybox:
          ansible_connection: local
          ansible_user: youruser
```

and set `base_ssh_pubkeys` in host_vars (the default reads the control machine's `~/.ssh/id_rsa.pub`).

## Not done yet


- Gemini Desktop, Claude Desktop: no install source chosen (see `roles/apps/defaults/main.yml`).
- A kickstart file for a hands-off install.
