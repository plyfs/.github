# PlyFS

> **Zero-extraction mounting, portable VFS abstraction, and 28+ filesystem/container engines — MIT core cleanly separated from optional GPL/LGPL plugins.**

[Website (`plyfs.github.io`)](https://plyfs.github.io) · [Core & CLI (`plyfs`)](https://github.com/plyfs/plyfs) · [Pure-MIT Engines (`plyfs-backends`)](https://github.com/plyfs/plyfs-backends) · [Optional GPL Plugins (`plyfs-plugins-gpl`)](https://github.com/plyfs/plyfs-plugins-gpl)

## Quick Install

- **Windows (PowerShell)**:
  ```powershell
  irm https://plyfs.github.io/install.ps1 | iex
  ```
- **Linux (FUSE3, x86_64)**:
  ```sh
  curl -fsSL https://plyfs.github.io/install.sh | sh
  ```

## Repositories & License Boundaries

| Repository | License Scope | Purpose |
|---|---|---|
| [`plyfs/plyfs`](https://github.com/plyfs/plyfs) | **MIT** | VFS abstraction (`plyfs::plyfs`), C11 ABI, Windows ProjFS / Linux FUSE3 `plyfs` CLI, MIT & Full-GPL Release assembly |
| [`plyfs/plyfs-backends`](https://github.com/plyfs/plyfs-backends) | **MIT / Permissive** | 25+ pure-MIT filesystem, container & remote block engines (`APFS`, `EROFS`, `F2FS`, `Ext2`, `Btrfs`, `XFS`, `WIM`, `DMG`, `QCOW2`, `VHDX`, `SquashFS`, `HTTP Range`, …) |
| [`plyfs/plyfs-plugins-gpl`](https://github.com/plyfs/plyfs-plugins-gpl) | **GPLv2+ / GPLv3 / LGPLv3** | Physically isolated optional Windows plugins (`WinFsp`, `Dokany 2`, `DwarFS`, `ntfs-3g`, `fuse2fs`) |
| [`plyfs/plyfs.github.io`](https://github.com/plyfs/plyfs.github.io) | **MIT** | Official landing page & installer CDN (`install.ps1` / `install.sh`) |
