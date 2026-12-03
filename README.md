<div align="center">

# ImmortalWrt AN758X · Linux 7.3.7

[中文](README_CN.md) | **English**

[![Kernel](https://img.shields.io/badge/kernel-7.3.7-red)](https://www.kernel.org/)
[![SoC](https://img.shields.io/badge/SoC-Airoha%20AN7581%20%2F%20AN7583-orange)]()
[![License](https://img.shields.io/badge/license-GPL--2.0-green)](https://spdx.org/licenses/GPL-2.0-only.html)

**Experimental branch**

An ImmortalWrt branch targeting Airoha AN758X ONU devices

</div>

---

> **⚠️ Most features have NOT been validated on real hardware; use with caution.**
>
> **Alpha software warning** — do not use this project on chips whose contents you cannot afford to lose.

## Status

| | |
|---|---|
| Origin | Fork of [naoki66/ImmortalWrt-for-Gemtek-brightspeed](https://github.com/naoki66/ImmortalWrt-for-Gemtek-brightspeed) at [`e3b8c65`](https://github.com/naoki66/ImmortalWrt-for-Gemtek-brightspeed/commit/e3b8c659c4) |
| Kernel | Linux **7.3.7** (upstream stable) |
| Default branch | `main` |
| Validation | `make target/linux/prepare` passes; not validated on hardware |

## About

An experimental [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) branch for Airoha AN758X ONU devices, tracking Linux 7.3.7.

## Supported devices

| Device | SoC | Storage | Network | PON | Notes |
|---|---|---|---|---|---|
| Gemtek XG2010G | AN7581 | UBI | 2×10G RTL8261N, 1×2.5G EN8811H, 1G switch port | EN7572 xPON | No SFP; includes FXS voice driver |
| VSOL V2902A-S | AN7583 | UBI | 1G LAN, 10G SFP+ | xPON | SFP+; AN7583 NPU |

The default management address is usually `192.168.1.1`, user `root`, no initial password.

## Branches

| Branch | Contents |
|---|---|
| `main` | Linux 7.3.7, default branch |

The Linux 6.18 branch and earlier history are kept in [ImmortalWrt-AN758X-backup](https://github.com/Kazusa1085/ImmortalWrt-AN758X-backup).

## Quick start

```bash
git clone https://github.com/Kazusa1085/ImmortalWrt-AN758X.git
cd ImmortalWrt-AN758X

./scripts/feeds update -a
./scripts/feeds install -a

cp defconfig/2010.config .config    # pick your device
make defconfig

make -j$(nproc) world
```

Full per-device configs live in `defconfig/`:

| File | Device |
|---|---|
| `040.config` | Nokia XG-040G-MD (UBI) |
| `1710.config` | Gemtek XR1710G |
| `2010.config` | Gemtek XG2010G (UBI) |
| `2010-2g.config` | Gemtek XG2010G 2G (UBI) |

Output:

```text
bin/targets/airoha/an7581/
bin/targets/airoha/an7583/
```

## Credits

### Upstream
- [immortalwrt/immortalwrt](https://github.com/immortalwrt/immortalwrt) - ImmortalWrt main project
- [immortalwrt/luci](https://github.com/immortalwrt/luci) - LuCI web interface
- [immortalwrt/packages](https://github.com/immortalwrt/packages) - Community package feed
- [openwrt/routing](https://github.com/openwrt/routing) - OpenWrt routing packages
- [openwrt/mt76](https://github.com/openwrt/mt76) - MediaTek WiFi driver

### References
- [naoki66/ImmortalWrt-for-Gemtek-brightspeed](https://github.com/naoki66/ImmortalWrt-for-Gemtek-brightspeed) - fork origin of this repository
- [YYH2913/openwrt](https://github.com/YYH2913/openwrt) - XR1710G 6.18 kernel integration reference (an7581-xr1710g.dts base structure)
- [hurrian/openwrt-w1700k](https://github.com/hurrian/openwrt-w1700k) - XR1710G PCIe 3.0 x2 patch reference (912 Gen3 speed negotiation)
- [lvcdy/openwrt_xr1710g](https://github.com/lvcdy/openwrt_xr1710g) - early XR1710G port reference (partition table, PHY config)

### XG2010G PON drivers and userspace
- [pbs05/openwrt-pon-drivers](https://github.com/pbs05/openwrt-pon-drivers) - XG2010G PON kernel drivers and new data path
- [naoki66/openwrt-pon-userspace](https://github.com/naoki66/openwrt-pon-userspace) - `airoha-ponctl`, `airoha-pond` and LuCI ONU userspace with IPTV/voice pages

### LuCI apps
- [naoki66/luci-app-airoha](https://github.com/naoki66/luci-app-airoha) - Airoha LuCI feed, including `luci-app-airoha-npu`
- [Gilly1970/Gemtek-W1700K](https://github.com/Gilly1970/Gemtek-W1700K) - Airoha fan control and FlowSense (commit db3f1c8)
- [sirpdboy/luci-app-lucky](https://github.com/sirpdboy/luci-app-lucky) - Lucky multipurpose tool

### Tooling
- [JetBrains](https://www.jetbrains.com/) - Development tool support
- [SourceForge](https://sourceforge.net/) - Mirror hosting

## License

[GPL-2.0-only](https://spdx.org/licenses/GPL-2.0-only.html) (inherited from ImmortalWrt).
