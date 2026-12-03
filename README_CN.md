<div align="center">

# ImmortalWrt AN758X · Linux 7.3.7

**中文** | [English](README.md)

[![Kernel](https://img.shields.io/badge/kernel-7.3.7-red)](https://www.kernel.org/)
[![SoC](https://img.shields.io/badge/SoC-Airoha%20AN7581%20%2F%20AN7583-orange)]()
[![License](https://img.shields.io/badge/license-GPL--2.0-green)](https://spdx.org/licenses/GPL-2.0-only.html)

**实验性分支**

面向 Airoha AN758X 平台的 ONU 设备

</div>

---

> **⚠️ 项目尚未完成实机验证，请谨慎使用。**
>
> **Alpha software warning** — do not use this project on chips whose contents you cannot afford to lose.

## 项目状态

| | |
|---|---|
| 来源 | Fork 自 [naoki66/ImmortalWrt-for-Gemtek-brightspeed](https://github.com/naoki66/ImmortalWrt-for-Gemtek-brightspeed) @ [`e3b8c65`](https://github.com/naoki66/ImmortalWrt-for-Gemtek-brightspeed/commit/e3b8c659c4) |
| 内核 | Linux **7.3.7**（上游 stable） |
| 默认分支 | `main` |
| 验证 | `make target/linux/prepare` 通过；实机未验证 |

## 简介

基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 的实验分支，面向 Airoha AN758X 平台的 ONU 设备，内核跟进到 Linux 7.3.7。

## 支持设备

| 设备 | SoC | 存储 | 网络 | 光接入 | 备注 |
|---|---|---|---|---|---|
| Gemtek XG2010G | AN7581 | UBI | 2×10G RTL8261N、1×2.5G EN8811H、1G 交换口 | EN7572 xPON | 无 SFP；含 FXS 语音驱动 |
| VSOL V2902A-S | AN7583 | UBI | 1G LAN、10G SFP+ | xPON | SFP+；AN7583 NPU |

管理地址默认通常为 `192.168.1.1`，用户名 `root`，初始无密码。

## 分支

| 分支 | 内容 |
|---|---|
| `main` | Linux 7.3.7，默认分支 |

Linux 6.18 分支与更早的历史保留在 [ImmortalWrt-AN758X-backup](https://github.com/Kazusa1085/ImmortalWrt-AN758X-backup)。

## 快速开始

```bash
git clone https://github.com/Kazusa1085/ImmortalWrt-AN758X.git
cd ImmortalWrt-AN758X

./scripts/feeds update -a
./scripts/feeds install -a

cp defconfig/2010.config .config    # 按机型选择
make defconfig

make -j$(nproc) world
```

`defconfig/` 下是各机型的完整配置：

| 文件 | 机型 |
|---|---|
| `040.config` | Nokia XG-040G-MD (UBI) |
| `1710.config` | Gemtek XR1710G |
| `2010.config` | Gemtek XG2010G (UBI) |
| `2010-2g.config` | Gemtek XG2010G 2G (UBI) |

产物位于：

```text
bin/targets/airoha/an7581/
bin/targets/airoha/an7583/
```

## 致谢

### 上游固件
- [immortalwrt/immortalwrt](https://github.com/immortalwrt/immortalwrt) - ImmortalWrt 主项目
- [immortalwrt/luci](https://github.com/immortalwrt/luci) - LuCI Web 界面
- [immortalwrt/packages](https://github.com/immortalwrt/packages) - 社区软件包仓库
- [openwrt/routing](https://github.com/openwrt/routing) - OpenWrt 路由相关包
- [openwrt/mt76](https://github.com/openwrt/mt76) - MediaTek WiFi 驱动

### 参考项目
- [naoki66/ImmortalWrt-for-Gemtek-brightspeed](https://github.com/naoki66/ImmortalWrt-for-Gemtek-brightspeed) - 本仓库的分叉来源
- [YYH2913/openwrt](https://github.com/YYH2913/openwrt) - XR1710G 6.18 内核集成参考（an7581-xr1710g.dts 基础结构）
- [hurrian/openwrt-w1700k](https://github.com/hurrian/openwrt-w1700k) - XR1710G PCIe 3.0 x2 补丁参考（912 Gen3 速度协商）
- [lvcdy/openwrt_xr1710g](https://github.com/lvcdy/openwrt_xr1710g) - XR1710G 早期移植参考（分区表、PHY 配置）

### XG2010G PON 驱动与用户态
- [pbs05/openwrt-pon-drivers](https://github.com/pbs05/openwrt-pon-drivers) - XG2010G PON 内核驱动及新栈数据面来源
- [naoki66/openwrt-pon-userspace](https://github.com/naoki66/openwrt-pon-userspace) - `airoha-ponctl`、`airoha-pond` 和整合 IPTV/语音页面的 LuCI ONU 用户态来源

### LuCI 应用来源
- [naoki66/luci-app-airoha](https://github.com/naoki66/luci-app-airoha) - Airoha LuCI 应用 feed，包含 `luci-app-airoha-npu`
- [Gilly1970/Gemtek-W1700K](https://github.com/Gilly1970/Gemtek-W1700K) - Airoha 风扇控制与 FlowSense（commit db3f1c8）
- [sirpdboy/luci-app-lucky](https://github.com/sirpdboy/luci-app-lucky) - Lucky 多功能工具

### 相关工具
- [JetBrains](https://www.jetbrains.com/) - 开发工具支持
- [SourceForge](https://sourceforge.net/) - 镜像托管

## 许可证

[GPL-2.0-only](https://spdx.org/licenses/GPL-2.0-only.html)（继承 ImmortalWrt）。
