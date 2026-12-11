# pineapple — custom OpenWrt firmware for the WiFi Pineapple Enterprise

Custom firmware for several Hak5 **WiFi Pineapple Enterprise** units, built as a
**private fork of upstream OpenWrt** (no Hak5 code). The goal is a DIY wireless
security-testing platform on modern OpenWrt + kernel, with the standard
open-source wireless-audit toolset, managed as a small fleet.

A `Makefile` clones a
pinned OpenWrt, applies our files overlay (device definition, DTS, config),
and builds the image, SDK, and ImageBuilder from one tree.

> **Status (2026-12):** Phases 0–2 are done. The image boots from SPI-NOR,
> flashes with `sysupgrade -n`, and puts its root overlay on the eMMC. Bring-up
> findings are in `docs/stock-recon.md`; what works and the known issues are in
> `README.md`. Phase 3 has started (gpsd and chrony). The text of the phases
> below is the original plan, with notes where things turned out differently.

## Hardware (confirmed)

Hak5 shop spec + docs; the "8devices Pineapple" module is an unrelated Wi-Fi-6E
part (name collision), **not** this board.

| | |
|---|---|
| SoC | Qualcomm **IPQ4019** — 4× ARM Cortex-A7 @ 716 MHz → OpenWrt target **`ipq40xx`** |
| RAM | 1 GB DDR3L (`memory@0`, `0x40000000`) |
| Boot flash | **32 MB SPI-NOR** (`jedec,spi-nor`), standard Qualcomm layout; `firmware` partition is a `denx,fit` (FIT) |
| Data storage | **4 GB eMMC** on a *separate* `sdhci@7824900` controller — persistent/overlay only, **not** in the boot path |
| Radio 0/1 | IPQ4019 built-in 2.4/5 GHz 2×2 ac wave-2 → **`ath10k`** (mainline); cal variant `Hak5-WiFi-Pineapple-Ent-1`, ART in NOR `0:ART` |
| Radio 2/3/4 | 3× MediaTek **MT7612U** (USB, 2.4/5 GHz 2×2) → **`mt76x2u`** (mainline), on the single `dwc3` USB3 host via internal hub |
| Ethernet | `qcom,ess-switch`: **gmac1 = WAN** (port 5, forced 1 Gbps), **gmac0 = LAN** (ports 1–4). Plus an internal **ASIX AX88179** behind the USB-C port, wired to switch port `lan3` (the host sees a USB NIC; the device needs no driver) |
| Console | UART `serial@78af000`, **GPIO16 TX / GPIO17 RX**, 115200 8N1 |
| LEDs / keys | 4× RGB status LEDs + reset button (GPIO53), all GPIO-mapped in the stock DTS |
| Power / form | 100–240 V AC, 1U rack, 160×244×41 mm |
| Recovery | Bootloader web recovery: hold reset on power, host static **172.16.42.42/24**, browse **http://172.16.42.1**, upload `.bin` |

**Stock firmware analysed:** `upgrade-ent-2.1.3-stable` (Oct 2022), OpenWrt-based,
**Linux 5.4.154**. Its FIT is **unsigned** (crc32 + sha1 integrity only). The
full decompiled stock device tree is at `docs/stock-pineapple-ent.dts` — model
`Hak5 WiFi Pineapple Enterprise 1.0`, compatible
`hak5,wifi-pineapple-enterprise-1`, `qcom,ipq4019`.

**Implication:** every active component has a mainline OpenWrt driver, and the
board is a near-textbook **ipq40xx SPI-NOR + FIT** device. The work is a
straightforward board bring-up (DTS we already have, image recipe producing a
FIT into the `firmware` partition, sysupgrade), **not** driver porting and
**not** a tricky eMMC boot chain.

## Strategy & decisions

- **Upstream OpenWrt, pinned.** Latest stable: the **25.12** series
  (`OPENWRT_VERSION ?= v25.12.6`, overridable; kernel 6.12.x). Security support
  for 24.10 ends Sept 2026, so 25.12 is the right base. Our changes live as a
  **files overlay + patches** applied to the clone; the clone is never committed.
- **Private fork.** Shortcuts allowed, no upstreaming goal. But write the DTS and
  partition map cleanly anyway — it's the difference between a maintainable fork
  and a brittle one, and costs little.
- **Keep the stock bootloader.** Do **not** reflash U-Boot. We make our kernel +
  rootfs load from the partitions the stock bootloader already expects. The Hak5
  web-recovery path (172.16.42.1) stays our un-brickable escape hatch throughout.
- **Never brick.** Before writing anything, take a full flash (`mtd0`–`mtd8`)
  and eMMC backup over UART/SSH, and keep the stock recovery `.bin` on hand. One unit is
  the designated guinea pig.
- **Fleet model (your answers):** one image for all units; **per-unit
  provisioning** on first boot; each unit **phones home over WireGuard**;
  **central OTA** via signed sysupgrade pulled from our server.

## Phases

### Phase 0 — Recon & backup (do before building anything)
The whole port hinges on facts only the live device has. Open the guinea-pig
unit, attach a 3.3 V USB-UART (115200 8N1), and over serial + root SSH capture:
- U-Boot: version, full `printenv`, `bootcmd`/`bootargs`, how it finds the kernel
  (eMMC partition? FIT image? `mmc`/`bootm` commands), and the recovery trigger.
- Kernel cmdline (`/proc/cmdline`), `/proc/partitions`, eMMC layout
  (`gpt`/`fdisk -l /dev/mmcblk0`, or `/proc/mtd` if any), mount map, A/B slots?
- The live **device tree**: `dtc -I fs /proc/device-tree > stock.dts` (gold — the
  basis for our DTS), plus `/sys/firmware/devicetree`.
- Radio mapping: `iw dev`, `iw phy`, `lsusb`, which phy is ath10k vs each
  mt76x2u, MAC assignments, calibration/ART data location for the ath10k.
- Switch/ethernet topology (`swconfig`/DSA, which port is WAN/LAN), ASIX NIC.
- **Backups:** `dd` the whole eMMC and the U-Boot env off the device; download
  the stock + RECOVERY `.bin` from downloads.hak5.org. Store under `backups/`.

Deliverable: `docs/stock-recon.md` + `backups/`. Gate for Phase 1.
**Done** (2026-11-15). U-Boot boots the FIT from SPI-NOR (`bootipq` from
`0:HLOS`); the eMMC is not in the boot path.

### Phase 1 — Boot upstream OpenWrt without touching flash
Build vanilla OpenWrt `ipq40xx` and prove our kernel runs on the board **from
RAM**, so a mistake can't brick it:
- `make` clones/configures/builds. Start from the generic
  ipq40xx config + our DTS derived from `stock.dts`.
- Boot an **initramfs** image via U-Boot over TFTP/`bootm` from the UART prompt
  (no flash write). Confirm: console, both ath10k radios, all 3 MT7612U,
  ethernet + switch, ASIX NIC, eMMC visible.
Deliverable: a RAM-booting initramfs that lights up every radio and NIC.
**Done** (2026-11-15). All five radios, the switch and the eMMC came up; the
missing `board.d` network entry was added as `patches/0002`.

### Phase 2 — DTS, device definition, sysupgrade (first flash)
- Finalise `qcom-ipq4019-wifi-pineapple-enterprise-1.dts` and the OpenWrt
  **device definition** (`patches/0001`): a FIT in the SPI-NOR `firmware`
  partition, the standard ipq40xx NOR sysupgrade, no custom `platform.sh`.
- Put the root overlay on eMMC `p2` (extroot, label `pine-overlay`) and clear
  it when a different build is flashed (`10-pineapple-emmc-overlay`,
  `79_pineapple_overlay`).
- First real flash to the guinea pig; verify upgrade + factory-reset + recovery
  all still work.
Deliverable: flashable + sysupgradeable image; recovery still proven.
**Done** for `sysupgrade -n` and U-Boot TFTP recovery. The A/B slot idea was
dropped: the NOR has one `firmware` partition, and U-Boot TFTP is the fallback.
Still open: a settings-preserving sysupgrade, factory reset, first boot over a
stock eMMC overlay, and Hak5's bootloader web recovery.

### Phase 3 — Image contents (the platform)
- **Done:** gpsd + chrony with a USB GPS as a fallback time source; WireGuard,
  tcpdump, `iw-full` and USB drivers in `diffconfig`.
- Package set: wireless-audit toolset from OpenWrt feeds (hostapd with the
  relevant features, aircrack-ng, kismet, tcpdump/hcxdumptool, bettercap, etc.),
  sized against 4 GB eMMC / 1 GB RAM.
- **Radio role config**: a clean uci/config scheme assigning the 5 radios to
  roles (AP / monitor / client) — our replacement for PineAP orchestration.
- Management UI: LuCI by default; decide later whether a thin custom control
  page is worth it. (Open question below.)
Deliverable: a daily-driver image.

### Phase 4 — Fleet (provisioning, phone-home, OTA)
- **Per-unit provisioning:** one image; a first-boot service reads a per-unit
  config (hostname, SSH keys, WireGuard keys, radio roles) from a committed
  per-unit file baked in at build (uci-defaults) or fetched once on first boot.
- **Phone-home:** WireGuard client to a central hub; each unit reachable over
  the tunnel. Keys per unit, generated at provision time.
- **Central OTA:** units pull signed sysupgrade images from our server; sign with
  usign/the OpenWrt key, verify on-device before applying.
Deliverable: flash → unit appears on the WireGuard net → OTA-updatable.

### Phase 5 — Harden & document
Fleet rollout to all units, recovery runbook, README,
reproducible pinned build in CI if wanted.

## Repo layout (proposed; `package/` and `provisioning/` do not exist yet)
```
pineapple/
  Makefile                      # clone OpenWrt $OPENWRT_VERSION, apply overlay, build image+SDK+IB
  diffconfig                    # minimal config diff
  files/                        # overlay applied into the OpenWrt tree
    target/linux/ipq40xx/...    # DTS, device definition, base-files (board.d)
    package/ ...                # our own packages (provisioning, phone-home, radio-roles)
  patches/                      # patches against the pinned OpenWrt
  provisioning/<hostname>.conf  # per-unit config (committed)
  docs/stock-recon.md
  backups/                      # eMMC + env dumps, stock/recovery .bin  (gitignored, large)
  README.md  PLAN.md
```

## Top risks / open questions
Risks 1–5 were resolved during bring-up (details in `docs/stock-recon.md`):

1. ~~**eMMC boot chain**~~ — **resolved.** Boot is SPI-NOR + `denx,fit`;
   `bootcmd` runs `bootipq`, which loads the FIT from `0:HLOS` (0x180000). The
   eMMC boot partitions are blank.
2. ~~**Signed/verified boot**~~ — **resolved.** Stock FIT is unsigned and the
   secure-boot fuse is not set; our own FIT boots with the stock U-Boot.
3. ~~**ath10k ART/calibration**~~ — **resolved.** Pre-calibration is read from
   `ART` over NVMEM; the MAC comes from ART 0x1006 (offset 0 is blank).
4. ~~**MT7612U / USB topology**~~ — **resolved.** All three MT7612U enumerate
   under 6.12; the ASIX NIC is wired to switch port `lan3`, not to the host USB.
5. ~~**eMMC usage**~~ — **resolved.** Stock used `p2` as extroot; we do the same
   with our own label, and leave `p1` unused.
6. **Management UI** — LuCI only, or a thin custom control surface for radio
   roles? (Decide in Phase 3.)
7. **WAN at 100 Mbps** — the `wan` port links at 1 Gbps, drops, and returns at
   100 Mbps; stock forced 1000/full on gmac1. Needs a DTS fix.

## Prerequisites (host)
OpenWrt build deps (Ubuntu/Debian): `build-essential clang flex bison g++ gawk
gettext git libncurses-dev libssl-dev python3-dev python3-setuptools rsync swig
unzip zlib1g-dev file wget`. Plus `device-tree-compiler` (dtc) and a 3.3 V
USB-UART adapter for bring-up.
