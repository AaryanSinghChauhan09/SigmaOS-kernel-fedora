# SigmaOS-kernel-fedora

Fedora kernel meta-component: dnf package plan, dracut modules, kernel cmdline

**Status:** Beta · rust · GPL-3.0-or-later

## Component Contract

- **Provides:** `kernel`, `fedora-kernel-profile`, `dracut-plan`, `kernel-cmdline`
- **Depends on:** none declared
- **Test evidence:** `6 tests green; CLI e2e verified (demo/params/plan/modules/conf/packages)`
- **Next milestone:** kernel flavors (kernel-rt), UKI/systemd-boot path, akmods, livepatch

## Modules

- `profile`

## Overview

Fedora kernel meta-component — dnf package plan, dracut modules,
kernel command line. Fedora member of the `SigmaOS-kernel-<distro>`
variant family.

- **Category:** Boot / Kernel
- **Language:** Rust
- **Provides:** kernel, fedora-kernel-profile, dracut-plan, kernel-cmdline

## What it does

- **`FEDORA_KERNEL_PACKAGES`** — ordered `dnf install` set:
  `kernel kernel-modules kernel-modules-extra kernel-headers
  kernel-devel dracut grub2-tools-efi grub2-tools-pc shim-x64
  linux-firmware`.
- **`DRACUT_MODULES`** — `add_dracutmodules` entries for
  `/etc/dracut.conf.d/sigmaos.conf` (storage/fs/network:
  storage, btrfs, xfs, ext4, dm, lvm, crypt, nfs, cifs, iscsi, nbd,
  resume, usrmount…).
- **`KernelParams`** — root spec + **`ro` default** +
  `DEFAULT_EXTRA` (`quiet splash rhgb` — Fedora graphical boot);
  `--no-defaults`/`--extra` overrides; whitespace rejected.
- **`install_plan`** — ordered `InstallStep`s: dnf install →
  dracut.conf.d write → `dracut --regenerate-all --force` →
  `grub2-mkconfig` (UKI/kernel-install noted) → bootloader cmdline.
- **`render_dracut_conf`/`render_dnf_step`** — config/command text.

## CLI

```sh
sigmaos-kernel-fedora params 'UUID=1234-ABCD' --extra foo=bar
sigmaos-kernel-fedora plan 'UUID=x' --rw
sigmaos-kernel-fedora modules|conf|packages|demo
```

## Honest limits

Plan/config *generation* only — does not run dnf, dracut, or
bootloaders. Replaces the placeholder `State` machine with a real
tested implementation (siblings: `SigmaOS-kernel-ubuntu`,
`SigmaOS-kernel-debian`, `SigmaOS-kernel-arch`).

## See Also

- [SigmaOS-kernel](https://github.com/AaryanSinghChauhan09/SigmaOS-kernel) — Kernel interface for SigmaOS userspace — read-only inspection: release/version, boot cmdline, loaded modules, sysctl params, feature probes (namespaces, cgroups, eBPF, io_uring, LSM)
- [SigmaOS-system-profile](https://github.com/AaryanSinghChauhan09/SigmaOS-system-profile) — system profiles
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers

## Build & Test

```sh
cargo build
cargo test
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --all -- --check
```

Part of the [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS)
multi-repository component ecosystem.

## License

GPL-3.0-or-later — see [LICENSE](../LICENSE).

## Links

- [Repository](https://github.com/AaryanSinghChauhan09/SigmaOS-kernel-fedora)
- [README](../README.md) · [AGENTS](../AGENTS.md) · [COMPONENT.toml](../COMPONENT.toml)
- [SigmaOS Fleet Registry](https://github.com/AaryanSinghChauhan09/SigmaOS)
- [SigmaOS Documentation](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki)
