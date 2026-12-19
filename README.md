# my-orange-pi-4-pro

Personal server setup on an **Orange Pi 4 Pro** (Allwinner A733) — full journal from initial research to current state.

## Background & Goal

The goal was to turn an Orange Pi 4 Pro into a self-hosted personal server with full-disk encryption, a modern kernel, and hardening suitable for remote access.

**Hardware:**
- Allwinner A733 (2×A76 @ 2.0 GHz + 6×A55 @ 1.8 GHz)
- 12 GB LPDDR5
- 128 GB microSD card (original boot media)
- 250 GB Samsung 970 EVO NVMe SSD (PCIe Gen3 x1)
- 16 MiB SPI-NOR flash (blank at start)

**Starting point:** Jonas5's Arch Linux ARM `6.18.68-sun60iw2` image ([jonas5/Allwinner-A733-kernel](https://github.com/jonas5/Allwinner-A733-kernel)), booting from SD via U-Boot → extlinux.

**Goals (8 items):**
1. Full-disk encryption (FDE) on NVMe
2. Btrfs with transparent compression `zstd:1`
3. LUKS2 encryption
4. User `archer-op4-pro` + sudoers, lock `root` and `alarm`
5. Global DNS → Quad9 (DoT)
6. TCP BBR + `fq` congestion control
7. 12 GB zRAM with `zstd` compression + VM tuning
8. UFW firewall — LAN SSH only, block everything from outside

**Boot chain target:** SPI-NOR → `boot0_spinor.fex` → EDK2 UEFI → GRUB → initramfs (LUKS unlock via SSH or console) → Btrfs NVMe root.

---

## Phase 0 — Recovery (Critical Mistakes & Fixes)

The first attempt to reboot after installing a new kernel **bricked the board**. This phase documents the mistakes and the recovery.

### Mistakes

| # | Mistake | Consequence |
|---|---------|-------------|
| 1 | Used `shutdown -r` from the **old** kernel (no `sunxi_reboot_fix`) | Board hung in PSCI `SYSTEM_RESET` — the reboot fix only works after the new kernel boots |
| 2 | `extlinux.conf` pointed to ELF `vmlinux` instead of flat `Image` | U-Boot's `booti` can't boot ELF — even after power-cycling, the board wouldn't boot |
| 3 | Autoloaded `dwmac-sun60iw2` without testing | Risked killing `eth0` (the out-of-tree GMAC driver matches the same DTB node as the in-tree driver) |
| 4 | Assumed 30-second boot time | Actual cold boot on SD: 60–120+ seconds. The verification script timed out before the board came back |

### Root Causes

- **Reboot hang**: The old kernel's PSCI `SYSTEM_RESET` hangs on A733. `sunxi_reboot_fix.ko` (priority 255 WDT restart handler) fixes this, but it only takes effect *after* the new kernel boots. The first transition must use `shutdown -h now` + physical power-on, not `shutdown -r`.
- **ELF vs flat Image**: U-Boot's `booti` expects a flat ARM64 `Image`, not an ELF `vmlinux`. The stock file at `/boot/vmlinux-*` was likely a flat Image (just misnamed). The new build's `$KDIR/vmlinux` is a true ELF.

### Recovery Steps

1. Power-cycle the board → stuck at Orange Pi logo (U-Boot alive, can't boot ELF)
2. Remove SD card, mount on another machine
3. `sed -i 's|linux /boot/vmlinux-6.18.68-sun60iw2|linux /boot/Image|' /boot/extlinux/extlinux.conf`
4. Remove `/etc/modules-load.d/dwmac-sun60iw2.conf` (network safety)
5. Put SD card back, power-cycle
6. Board boots new kernel, SSH works

### Proven Fixes

- **`sunxi_reboot_fix.ko`**: registers a priority-255 hardware watchdog restart handler at `0x02050000`. After installation, `shutdown -r now` works reliably.
- **extlinux.conf `LINUX` line**: must point at `/boot/Image` (flat), never `/boot/vmlinux-*` (ELF).
- **Boot time**: always use a 3-minute polling loop (`for i in $(seq 1 36); do ... sleep 5; done`) when waiting for a board to come back after shutdown/reboot.

### Known Limitation: `shutdown -h` (Power Off)

`sunxi_reboot_fix` only fixes `SYSTEM_RESET` (reboot). `shutdown -h` uses PSCI `SYSTEM_OFF`, which still hangs on A733. Workaround: use `shutdown -r` (reboot) or the physical power button / unplug power. A PMIC-based power-off fix (AXP8191) is a future enhancement.

---

## Phase 1 — Kernel + Driver Rebuild

Built a custom `6.18.68-sun60iw2` kernel with features the stock defconfig disables.

### What was enabled

The stock Jonas5 defconfig disables `CONFIG_BTRFS_FS`, `CONFIG_DM_CRYPT`, `CONFIG_TCP_CONG_ADVANCED` (BBR), `CONFIG_NET_SCH_FQ`, and `CONFIG_ZRAM_BACKEND_ZSTD`. The rebuild enables all of them.

### Out-of-tree modules (6 total)

Jonas5's CI build skipped out-of-tree modules because `python3` was absent on the CI runner. The rebuild builds and installs all 6:

| Module | Purpose |
|--------|---------|
| `sunxi_reboot_fix.ko` | Hardware watchdog restart handler (fixes `shutdown -r`) |
| `vipcore.ko` | VIP9000 NPU driver (`/dev/vipcore`) |
| `aic8800_bsp.ko` | AIC8800 Wi-Fi/BT SDIO driver |
| `aic8800_fdrv.ko` | AIC8800 Wi-Fi driver |
| `aic8800_btlpm.ko` | AIC8800 Bluetooth driver |
| `dwmac-sun60iw2.ko` | Hardened GMAC-210 driver (tested working on OPi 4 Pro) |

### Key build fixes

1. **`export BSP_TOP="$PWD/bsp/"`** — mandatory before `make olddefconfig`. The BSP `Kconfig` does `source "$(BSP_TOP)platform/Kconfig"`. Without it, the build fails with `can't open file "platform/Kconfig"`.

2. **Copy BSP tree INSIDE the kernel source** as `<ksrc>/bsp/` (not a sibling directory). The BSP patches use paths like `a/bsp/drivers/...` which resolve relative to the kernel root.

3. **`dwmac_sun60iw2` confirmed working** on OPi 4 Pro — `eth0` at 1000 Mbps Full Duplex. This was the out-of-tree hardened GMAC driver that Jonas5's docs recommended.

### Build recipe (canonical order)

```
extract kernel → copy BSP INTO <ksrc>/bsp/ → export BSP_TOP=<ksrc>/bsp/
→ apply BSP fixup patches → apply kernel patches → seed .config
→ olddefconfig → make -j8 Image modules dtbs
```

### Artifacts

- `/boot/Image` — 27.2 MB flat ARM64 Image
- `/boot/board.dtb` — device tree for OPi 4 Pro
- `/boot/initramfs-linux.img` — initial RAM filesystem
- `/lib/modules/6.18.68-sun60iw2/` — stripped module tree + 6 out-of-tree modules

---

## Phase 2 — EDK2 UEFI + GRUB Build

Built the boot artifacts for standalone NVMe boot natively on the board.

### Artifacts

| File | Size | Purpose |
|------|------|---------|
| `edk2-boot_package.fex` | 3.7 MB | EDK2 UEFI firmware (TOC1 package) |
| `boot0_spinor.fex` | 237 KB | Allwinner SPL for SPI-NOR boot |
| `BOOTAA64.EFI` | 1.1 MB | GRUB arm64-efi bootloader |

### Build process

1. Clone `tianocore/edk2` at `b03a21a63e` with `--filter=blob:none`
2. Clone `by-ai-for-ai/edk2-a733` overlay
3. Symlink platform dirs, apply patches
4. Build `OrangePi4Pro.dsc` (`-a AARCH64 -t GCC -b DEBUG`)
5. Patch `_ModuleEntryPoint` branch at FD offset 4
6. Pack `edk2-boot_package.fex` using `mkpackage.py`

### Key fix: cross-tool symlinks on native ARM64

`mkpackage.py` hardcodes `aarch64-linux-gnu-as` and `aarch64-linux-gnu-objcopy`. On the native ARM64 board, we have `as` and `objcopy`. Fixed by creating symlinks:

```bash
ln -sf /usr/bin/as /usr/local/bin/aarch64-linux-gnu-as
ln -sf /usr/bin/objcopy /usr/local/bin/aarch64-linux-gnu-objcopy
# (also objdump, ld, gcc)
```

### GRUB modules

```
part_gpt part_msdos fat ext2 btrfs zstd luks2 cryptodisk gcry_sha256
normal linux boot configfile search search_fs_uuid echo test all_video gzio
```

---

## Phase 3 — NVMe Migration + FDE

### Storage layout

| Partition | Size | Type | Purpose |
|-----------|------|------|---------|
| `/dev/nvme0n1p1` | 512 MiB | FAT32 | EFI System Partition (`/boot/efi`) |
| `/dev/nvme0n1p2` | 232.4 GiB | LUKS2 | Encrypted root (Btrfs) |

### LUKS2 configuration

- Cipher: AES-XTS 512-bit
- PBKDF: Argon2id (time cost 4, ~400 MB memory, 4 threads)
- Passphrase set via `cryptsetup luksChangeKey` (after fixing an initial empty-passphrase bug)

### Btrfs subvolumes

| Subvolume | Mount point | Purpose |
|-----------|-------------|---------|
| `@` | `/` | Root filesystem |
| `@home` | `/home` | Home directories |
| `@var_log` | `/var/log` | Log files (isolated for snapshots) |
| `@snapshots` | `/snapshots` | Btrfs snapshots |

All mounted with `compress=zstd:1,ssd,discard=async,space_cache=v2`.

### SSH initramfs unlock (Dropbear)

Instead of typing the LUKS passphrase at every boot, the initramfs starts a Dropbear SSH server on `eth0` (DHCP). Unlock remotely:

```bash
ssh -i ~/.ssh/op4-luks-unlock root@192.168.1.38
cryptroot-unlock
```

- **SSH key auth**: ed25519 key pair; public key in `/etc/dropbear/authorized_keys`
- **Console fallback**: `sd-encrypt` hook also accepts the passphrase on HDMI/serial
- **mkinitcpio hooks**: `base systemd autodetect modconf kms keyboard sd-vconsole block sd-encrypt netconf dropbear filesystems fsck`

### Key fix: empty passphrase

The initial `cryptsetup luksFormat` was answered with an empty line (the pty runner didn't send the LUKS prompt). Fixed with `cryptsetup luksChangeKey` to change from empty to the user's passphrase. The Argon2id salt and parameters were regenerated during the key change.

### Backups

- **LUKS header**: `cryptsetup luksHeaderBackup /dev/nvme0n1p2 --header-backup-file luks-header-backup.img`
- **SSH private key**: backed up to project `backups/` directory
- **Original SD files**: `/boot/sd-orig-backup/` (Image, initramfs, board.dtb)

---

## Phase 4 — SPI-NOR Flash (IN PROGRESS — DEBUGGING)

### What works

- ✅ SPI-NOR flashed with `boot0_spinor.fex` @ `0x0` + `edk2-boot_package.fex` @ `0x40000` (verified byte-for-byte)
- ✅ Magic bytes confirmed: `eGON.BT0` at offset 0, `sunxi-package` at offset `0x40000`
- ✅ SPI → boot0 → EDK2 → GRUB chain works (EDK2 logo + boot menu visible)

### Current struggle: kernel hangs after GRUB

When booting from SPI → EDK2 → GRUB → NVMe, the kernel hangs right after:

```
AW BSP version: allwinner-bsp 656a550
```

This is very early in boot — before `vipcore` would load. SSH doesn't work, no LUKS prompt on HDMI.

**What was tried:**
1. Added `module_blacklist=vipcore` to GRUB kernel cmdline — didn't help (hang is before vipcore)
2. Added `console=tty1` for HDMI LUKS prompt — HDMI needs switcher toggle to show anything after GRUB

**Current hypothesis:** The extra initramfs modules (`dwmac_sun60iw2`, `stmmac_platform`) or hooks (`netconf`, `dropbear`) are hanging on probe during early initramfs. The SD boot (minimal initramfs) works fine.

**Next step:** Strip the NVMe initramfs to a minimal set (just `nvme nvme_core btrfs dm_crypt`, no `netconf`/`dropbear`), test SPI boot, then add extras back one by one.

---

## Phase 5 — Hardening (NOT STARTED)

Remaining items:
1. Create user `archer-op4-pro` with sudoers, lock `root` and `alarm`
2. Global DNS → Quad9 (DoT): `tls://dns.quad9.net`
3. TCP BBR + `fq` congestion control
4. 12 GB zRAM with `zstd` compression + VM tuning
5. UFW firewall — LAN SSH only (`192.168.1.0/24`), block everything else

---

## Proven Fixes Summary

| Issue | Fix | Status |
|-------|-----|--------|
| `shutdown -r` hangs | `sunxi_reboot_fix.ko` (priority 255 WDT handler) | ✅ Proven |
| ELF `vmlinux` won't boot | Point `extlinux.conf` at flat `/boot/Image` | ✅ Proven |
| `dwmac_sun60iw2` autoload risk | Tested manually first, confirmed working | ✅ Proven |
| Boot time too short | 3-minute polling loop | ✅ Proven |
| Empty LUKS passphrase | `cryptsetup luksChangeKey` | ✅ Proven |
| SSH initramfs unlock | Dropbear + netconf + sd-encrypt hooks | ✅ Built |
| `shutdown -h` (power off) | **NOT FIXED** — PSCI `SYSTEM_OFF` still hangs | ⚠️ Known limitation |
| SPI boot kernel hang | **DEBUGGING** — likely initramfs extras | 🔄 In progress |

---

## Key Files & Paths

| Path | Purpose |
|------|---------|
| `/boot/extlinux/extlinux.conf` | SD boot config (must point at `/boot/Image`) |
| `/boot/efi/EFI/BOOT/grub.cfg` | SPI boot config (GRUB) |
| `/boot/efi/initramfs-linux.img` | NVMe initramfs (with LUKS unlock) |
| `/lib/modules/6.18.68-sun60iw2/` | Kernel module tree |
| `/root/edk2-artifacts/` | EDK2 + GRUB build artifacts |
| `/root/luks-header-backup.img` | LUKS header backup |
| `/root/luks-unlock-key-backup/` | SSH key for remote unlock |

---

## References

- [jonas5/Allwinner-A733-kernel](https://github.com/jonas5/Allwinner-A733-kernel) — kernel, drivers, CI scripts
- [by-ai-for-ai/edk2-a733](https://github.com/by-ai-for-ai/edk2-a733) — EDK2 UEFI for A733
- [alexcaoys/allwinner-bsp](https://github.com/alexcaoys/allwinner-bsp) — BSP kernel source
- [raccoon.ing](https://raccoon.ing/) — driver packs (retired for 6.18.67+)
