# Fedora

Scripts to setup a fresh Fedora install to bring it in line with my custom [Bazzite](https://github.com/aschlenker/bazzite-build) images. Unlike the custom Bazzite images, this project can use CDEmu even with Secure Boot enabled.

## Usage

Run a script directly:

```bash
./scripts/postinstall
```

Every step asks first: `y` runs it, `n` skips it, `a` aborts. When a reboot is needed, the script will offer to do so.

## Scripts

All scripts in `scripts/`:

- `postinstall` – updates Fedora and offers a selection of setup steps.
- `debloat` – removes an opinionated set of preinstalled apps.
- `gpu-amd` – AMD hardware-accelerated codecs and ROCm.
- `gpu-intel` – Intel hardware-accelerated codecs.
- `gpu-nvidia` – NVIDIA drivers and hardware-accelerated codecs.
- `cdemu` – CDEmu virtual optical drives.

## Secure Boot

`gpu-nvidia` and `cdemu` install kernel modules that need signing. If Secure Boot is enabled, they offer to set up a signing key. Follow the on-screen instructions closely.

> [!IMPORTANT]
> Firmware updates may erase the key, so re-run the script if modules stop loading.

## Requirements

A freshly installed `Fedora Workstation` or `Fedora KDE Plasma` with `sudo` and an ordinary user account.
