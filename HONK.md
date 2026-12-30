# Honk、Doona 与 Vantage 集成说明

本分支（`honk-vantage`）把 Honk 核心、Doona 面板和 Vantage 主题/仪表盘直接放进本树，不依赖额外 feed。相关代码位于 `package/honk`、`package/luci-app-honk`、`package/vmlinux-btf` 以及五个 `package/luci-*-vantage` 包。

| 组件 | 说明 | 上游 | 许可 |
|---|---|---|---|
| `honk` | eBPF 透明代理核心（兼容 dae 配置），使用预编译核心 | [daeuniverse/honk](https://github.com/daeuniverse/honk) | GPL-3.0-only |
| `luci-app-honk` | Honk 的静态 Web 面板 Doona 及 LuCI 管理页面 | [Zakkaus/doona](https://github.com/Zakkaus/doona) | GPL-3.0-only |
| `vmlinux-btf` | 可选的内核分离 BTF，供没有 `CONFIG_DEBUG_INFO_BTF` 的固件使用 | kenzok8 | GPL-3.0-only |
| Vantage 五包 | LuCI 主题、仪表盘及流量/Tailscale/更新器附加包 | [anothaDev/luci-theme-vantage](https://github.com/anothaDev/luci-theme-vantage) | GPL-3.0-or-later（主题另含 OFL-1.1 字体） |

## 目录

- [概览](#概览)
- [支持设备与内核 BTF](#支持设备与内核-btf)
- [上游来源与版本](#上游来源与版本)
- [构建与持续集成](#构建与持续集成)
- [使用与配置](#使用与配置)
- [存储模式](#存储模式)
- [地理数据](#地理数据)
- [Vantage 主题与仪表盘](#vantage-主题与仪表盘)
- [审查与维护](#审查与维护)
- [历史踩坑附录](#历史踩坑附录)

## 概览

当前树中的版本与固定点：

| 包 | 当前版本 | 上游内容 |
|---|---|---|
| `honk` | `2026.12.24-r1` | 核心 `v0.1.0-beta.8`，`CORE_COMMIT=a0d602b353ab565babcc724d18dbaa9d49783c53`，`HONK_SOURCE_TAG=source-51541280049` |
| `luci-app-honk` | `2026.12.24.1-r1` | Doona `0.1.0-rc.10`，commit `d3caa9431a0ae41ad598e413236d80ec6f842e6b` |
| Vantage 五包 | `1.5.2-r1` | 上游 tag `v1.5.2`，commit `a57525fe9173e34999e7c04005c45a30f5198092` |

`config/honk-doona.config` 只选 `honk`、`luci-app-honk` 和 BTF 内核配置；`friendlyarm_nanopi-r5s` 设备 profile 也默认只带 `honk luci-app-honk`。**Vantage 不会自动选中**，需要在 `.config` 里自行选择，详见 [Vantage 主题与仪表盘](#vantage-主题与仪表盘)。

## 支持设备与内核 BTF

### 预编译核心支持的架构

Honk 是 CO-RE eBPF 程序，需要内核 BTF；预编译核心只提供 `x86_64` 与 `aarch64` 两套归档。当前树中对应的 subtarget 共 **23 个**：

- `x86_64`（2 个）：`x86/64`、`uml/generic`
- `aarch64`（21 个）：`airoha/an7581`、`airoha/an7583`、`airoha/an7589`、`bcm27xx/bcm2710`、`bcm27xx/bcm2711`、`bcm27xx/bcm2712`、`bcm4908/generic`、`imx/cortexa53`、`layerscape/armv8_64b`、`mediatek/filogic`、`mediatek/mt7622`、`microchipsw/lan969x`、`mvebu/cortexa53`、`mvebu/cortexa72`、`qualcommax/ipq807x`、`qualcommax/ipq60xx`、`qualcommax/ipq50xx`、`qualcommbe/ipq95xx`、`realtek/rtl933x`、`rockchip/armv8`、`sunxi/cortexa53`

`package/honk/Makefile` 仍保留了 `arm_*` 的分支，但 `HONK_ASSET_ARMV7` / `HONK_HASH_ARMV7` 未定义；上游 `v2026.12.24` 已从稳定通道移除 ARMv7 核心，因此 `arm_*` 构建会在准备阶段明确报“没有预编译核心”，不会去下载不存在的归档。

### 内核 BTF

运行条件为 Linux 6.12 及以上的稳定通道核心；兼容通道核心要求 Linux 6.6.40 及以上（健康卡会分别显示 `stable` / `linux66`）。当前固定的是稳定通道核心。

核心和控制脚本按以下顺序寻找 BTF：

1. 环境变量 `HONK_VMLINUX_BTF` 指定的文件（设置后只认它，读不到会直接报错，不再回退）；
2. `/sys/kernel/btf/vmlinux`；
3. `/usr/lib/debug/boot/vmlinux`。

因此 **内核自带的 BTF 和分离 BTF 都可用**。`package/vmlinux-btf` 用同一份内核源码和配置构建 shadow kernel，再用 `pahole` 导出分离 BTF 到 `/usr/lib/debug/boot/vmlinux`，并建立 `/usr/lib/debug/boot/vmlinux-$(uname -r)` 软链；它适用于内核没有启用 `CONFIG_DEBUG_INFO_BTF` 的固件，但必须与运行内核版本匹配。`control.sh` 的 `kernel_btf_path()` 与核心采用相同顺序，维护页健康卡也会区分 `Kernel BTF` 与 `External BTF`。

本树在 `config/Config-kernel.in` 中为支持列表中涉及的 target/subtarget 默认打开 `KERNEL_DEBUG_INFO_BTF`（不限于 `BUILDBOT`），并通过 `select DWARVES` 使用树内的 pahole；`config/honk-doona.config` 也显式写入：

```text
CONFIG_KERNEL_DEBUG_INFO_BTF=y
# CONFIG_KERNEL_DEBUG_INFO_REDUCED is not set
```

原因是 `DEBUG_INFO_BTF` 依赖 `KERNEL_DEBUG_INFO && !KERNEL_DEBUG_INFO_REDUCED`。代价是内核镜像会增加 `.BTF` 段（约 4 MB 量级），构建目录保留完整 DWARF 会使内核编译更慢、占用更大；随固件发出的镜像只增加 BTF 段，不包含完整 DWARF。

## 上游来源与版本

Honk 与 `luci-app-honk` 的包版本跟随 [kenzok8/openwrt-honk](https://github.com/kenzok8/openwrt-honk) 的每次发布，但两个包各自保持自己的版本号：上游的 `release-manifest.json` 分别给出 `honk_version` 与 `luci_version`，哪一个包的内容变化就只提升哪一个包的版本。当前 `honk` 为 `2026.12.24-r1`，`luci-app-honk` 为 `2026.12.24.1-r1`。

两个 Makefile 使用相同的 `HONK_SOURCE_TAG`，核心归档哈希只有 `HONK_HASH_X86_64` 与 `HONK_HASH_AARCH64`；Doona 归档使用独立的 `PKG_HASH`。源构建时 `package/honk` 可能安装 `provenance.json` 记录实际来源；普通 feed 构建没有该文件也能正常安装。由于同名版本可能包含与本树不同 pin 的内容，不要把上游软件源的同名 Honk/Doona 包与本树的包混装。

Vantage 由独立仓库发布，当前五个包全部固定在上游 `v1.5.2`，包内文件与上游标签逐字节一致；版本管理见 [Vantage 主题与仪表盘](#vantage-主题与仪表盘)。

## 构建与持续集成

### 本地构建

```bash
git clone -b honk-vantage https://github.com/Hansen1018/immortalwrt-honk.git
cd immortalwrt-honk
./scripts/feeds update -a && ./scripts/feeds install -a

cat > .config <<'EOF'
CONFIG_TARGET_rockchip=y
CONFIG_TARGET_rockchip_armv8=y
CONFIG_TARGET_rockchip_armv8_DEVICE_friendlyarm_nanopi-r5s=y
EOF

# honk、luci-app-honk 与 BTF 内核
cat config/honk-doona.config >> .config

# 可选：Vantage 五包（不加这几行则不会编入镜像）
cat >> .config <<'EOF'
CONFIG_PACKAGE_luci-theme-vantage=y
CONFIG_PACKAGE_luci-app-vantage=y
CONFIG_PACKAGE_luci-app-vantage-traffic=y
CONFIG_PACKAGE_luci-app-vantage-tailscale=y
CONFIG_PACKAGE_luci-app-vantage-updater=y
EOF

make defconfig
make -j$(nproc)
```

`config/honk-doona.config` 只包含 `CONFIG_PACKAGE_honk=y`、`CONFIG_PACKAGE_luci-app-honk=y`、`CONFIG_KERNEL_DEBUG_INFO_BTF=y` 与关闭 `DEBUG_INFO_REDUCED`。`friendlyarm_nanopi-r5s` 的设备 profile 在 `target/linux/rockchip/image/armv8.mk` 中默认带 `honk luci-app-honk`，因此该设备不追加种子配置也会选中这两个包。如果启用了 `CONFIG_LUCI_LANG_zh_Hans=y`，Vantage 的五个中文翻译包也会生成：`luci-i18n-vantage-theme-zh-cn`、`luci-i18n-vantage-zh-cn`、`luci-i18n-vantage-traffic-zh-cn`、`luci-i18n-vantage-tailscale-zh-cn`、`luci-i18n-vantage-updater-zh-cn`。

### GitHub Actions

`.github/workflows/build-honk-doona.yml` 的触发与限制：

- 推送到 `honk-vantage` 分支、手动 `workflow_dispatch`，以及每日定时 `0 18 * * *`（UTC）；
- `concurrency` 按 workflow + ref 分组，`cancel-in-progress: true`，向同一分支推送会取消尚未完成的同分支构建；推送前应确认没有正在运行的同分支 build；
- 运行在 `ubuntu-22.04`，`timeout-minutes: 360`；
- 手动输入 `target`、`subtarget`、`device` 都是下拉选择，当前列表为 **22 个 target / 43 个 subtarget / 780 个 device**；默认值为 `rockchip`、`rockchip/armv8`、`friendlyarm_nanopi-r5s`；
- 构建前校验 `target` 与 `subtarget` 前缀匹配，并校验 device 属于该 subtarget；缓存 `dl` 与 `~/.ccache`；
- 产物上传路径为 `*.img.gz`、`*.bin`、`*.ubi`、`*.itb`、`*.manifest`，找不到文件会使任务失败。

列表生成脚本 `scripts/gen-honk-workflow-options.py` 在当前树上实际输出 **24 个 target / 46 个 subtarget / 813 个 device**，并且其注释和筛选规则仍把 ARMv7 当作有预编译核心的架构（会带入 `airoha/an7589`、`exynos/cortexa9`、`realtek/rtl933x` 等额外项），与 workflow 现有列表不一致。该脚本需要先执行 `make defconfig` 生成 `tmp/.config-target.in`；刷新前应先人工核对并修正脚本中的架构规则，不要直接覆盖 workflow。

## 使用与配置

### 刷机后

- LuCI 管理页入口：`http://<路由器IP>/cgi-bin/luci/admin/services/honk/`，包含 Overview、Configuration、Logs、Maintenance 四个页面；`dashboard` 与 `settings` 是隐藏的别名，均指向 Overview。
- 服务首次安装后 init 脚本已启用、`boot_enabled=1`，但 `honk.main.enabled` 初始为 `0`，因此首次不会自动运行。可在 Overview 点击 **Start**，或执行：

```bash
uci set honk.main.enabled=1
uci commit honk
/etc/init.d/honk restart
```

- 开机脚本会在等待 LAN IPv4 最多 15 秒后拉起服务，兼容启动较慢的网卡。首次启动的控制脚本会经 `ensure_runtime_ready()` 自动适配运行期字段（LAN 接口、监听地址、nfqueue、本机直连规则），保留已有的订阅、节点、组和路由，并把 `initialized` 与 `boot_enabled` 置为 `1`。当前 LuCI 概览页没有“首次初始化”或创建管理员表单；管理员账号由 Doona 首次打开时的设置流程创建。
- 首次启动完成后 Doona 监听在所选 LAN 地址的 `9527` 端口，可从 Overview 的 **Open Doona** 打开，或访问 `http://<路由器IP>:9527/ui/`。默认配置中的 `native_api` 使用 `/usr/share/doona` 作为静态 UI，`data_dir` 为 `/etc/honk`。
- 运行依赖包括 `bpffs` 挂载到 `/sys/fs/bpf`（系统启动脚本负责）、内核模块 `sch_ingress`、`cls_bpf`、`veth`、`nft_queue`、`nfnetlink_queue`（由 `kmod-sched-core`、`kmod-sched-bpf`、`kmod-veth`、`kmod-nft-queue` 提供）以及 `ip-full` 的 `ip` 命令。`honk` 包还依赖 `ca-bundle`、`curl`、`jsonfilter`、`jshn`、`sqlite3-cli`、`usign`、`coreutils-stat`、`v2ray-geoip`、`v2ray-geosite` 等。

### 页面功能

- **Overview**：服务状态、核心/Doona/内核/存储模式信息、Start/Stop/Restart、连通性检查、Open Doona/Open Clash、服务设置（LAN 接口、监听端口、Clash API 开关/端口/密钥/清除密钥）。存储模式只显示配置值与核心实际运行值，不一致时告警，**没有切换存储模式的控件**。
- **Configuration**：订阅/节点导入、完整配置导入并启动、直接编辑配置、Save draft、Check、Save and apply。Save and apply 会先停止服务、备份并替换 `/etc/honk/config.dae`，db 模式下调用 `control.sh sync-db import` 写入新的修订后再启动；失败时回滚。
- **Logs**：按来源和级别读取日志。
- **Maintenance**：地理数据卡片（两条更新入口与自动更新设置）、软件包更新卡片（升级 `honk`/`luci-app-honk`）、配置备份（导出 `/tmp/honk-backup.tar.gz`、上传恢复 `/tmp/honk-maintenance/restore.tar.gz`、Restore config、Reset administrator）以及可折叠的系统健康卡片。健康卡片默认记住展开状态（浏览器 `localStorage` 的 `honk.maintenance.health.open`），检查内容为内核通道、BTF 来源（内核/外部）、bpffs、nfqueue、IPv4 转发以及与 `dae`/`daed`/`mihomo`/`sing-box`/`clash` 的进程冲突。

### 管理员与状态库

管理员记录保存在核心状态库 `/etc/honk/state/honk.db` 的 `admin` 表中，该库使用 SQLite WAL 模式。核心收到正常退出信号时不会主动 checkpoint，因此本树在停服务、重置管理员等时机执行 `maintenance.sh checkpoint`（`PRAGMA wal_checkpoint(TRUNCATE)`），避免 `-wal` 丢失后出现“Doona 要求新建管理员而 LuCI 仍显示已初始化”的情况。

Maintenance 页的两个重置操作不同：

- **Reset administrator**：停止服务，执行 `honk-core admin reset`，checkpoint，并把 `honk.main.initialized=0`、`honk.main.enabled=0`。只清管理员，订阅、节点和路由保留；之后由 Doona 重新建立管理员并启动服务。
- **Restore config**：把随包的 `/usr/share/honk/default-config.dae` 原样写回 `/etc/honk/config.dae`，清理用户数据但保留管理员账号（业务状态被清除，旧状态库归档到 `/etc/honk-pre-reset/honk.db.<时间戳>`），同时把服务停止并关闭启用。

## 存储模式

### 两种模式

`honk.main.store` 决定核心启动参数和配置来源，默认值为 `db`。旧固件升级时若 `/etc/config/honk` 缺少该键，`90-honk-boot` 会补成 `db`；db 模式下开机还会执行 `control.sh sync-db mirror`。

| 模式 | 核心启动方式 | 配置来源与生效方式 | 导入/修订历史 | Clash API |
|---|---|---|---|---|
| `db`（默认） | `honk-core --config /etc/honk/config.dae --store db --data-dir <global.data_dir>` | 运行中核心使用状态库里的活动修订；单纯手改 `/etc/honk/config.dae` 不会自行生效 | 由核心状态库提供导入与修订历史 | 核心拒绝同时启用，启动前会移除 Clash API 配置块 |
| `file` | `honk-core --config /etc/honk/config.dae --data-dir <global.data_dir>` | 以 `/etc/honk/config.dae` 为准 | 不提供导入与修订历史 | 可使用 Clash API |

`db` 模式启动前核心会做 fail-closed 检查：`experimental.native_api.enabled: true`、`experimental.native_api.config_write: true`、存在管理员凭据，并且 `--data-dir` 必须与配置中的 `global.data_dir` 完全一致（本树为 `/etc/honk`）。`honk.init` 会从配置读取 `data_dir` 后传给核心。db 模式下启动脚本会先剥离 Clash API 配置块（必要时留下 `.config-before-strip.dae` 备份），因为核心会以 `experimental.clash_api.external_controller is set; --store db runs without the Clash API` 拒绝启动。

### 切换与生效

- 概览页的 **Store mode** 只是显示：分别展示配置中的模式和核心实际运行的模式，不一致时给出告警。切换应使用命令行：

```bash
uci set honk.main.store='db'   # 或 'file'
uci commit honk
/etc/init.d/honk restart
```

- 从 `db` 切到 `file` 前，建议先停止服务并把状态库中的活动配置导出为文件，避免丢失运行时修订：

```bash
/etc/init.d/honk stop
honk-core config export --out /etc/honk/config.dae --data-dir /etc/honk
uci set honk.main.store='file'
uci commit honk
/etc/init.d/honk start
```

也可以在服务停止时执行 `control.sh sync-db mirror` 把活动配置同步到文件；`sync-db` 检测到核心正在运行时会直接返回 `core_running`，不会操作状态库。

- `db` 模式下修改配置应使用 Doona 面板的导入/修订历史，或 LuCI Configuration 页的编辑后 **Save and apply**（它会停止服务、替换文件、执行 `sync-db import` 并重启）。`file` 模式下 `/etc/honk/config.dae` 是权威来源，核心不提供配置导入和修订历史。
- Clash API 只能在 `file` 模式下使用；在 `db` 模式下不要把 `experimental.clash_api` 配进运行配置。

## 地理数据

### 共享目录与文件校验

地理数据文件存放在共享目录：

- `/usr/share/v2ray/geoip.dat`
- `/usr/share/v2ray/geosite.dat`

`package/honk` 安装 `/usr/share/honk/geoip.dat`、`/usr/share/honk/geosite.dat` 两个软链指向 `../v2ray/` 中的同名文件；`honk.init` 设置 `DAE_LOCATION_ASSET=/usr/share/v2ray`。软件包依赖 `v2ray-geoip` 与 `v2ray-geosite`，它们提供初始种子；Honk、Doona、daede 等共用同一份文件，闪存上只保留一份。

- 默认 `/etc/honk/config.dae` 中写有 `assets { geodata { auto_update: false } }`，关闭核心自带的定时更新，避免与 LuCI 定时任务同时替换文件。
- `90-honk-boot` 会在启动时把 `/etc/honk/geoip.dat`、`/etc/honk/geosite.dat` 中残留的普通文件副本（非软链）与共享目录比较，较新的副本移动回 `/usr/share/v2ray/`，并清掉旧的 `.previous` 文件。
- `control.sh` 的 `check_geo()` 只检查共享目录中的两个文件存在且各自不小于 `65536` 字节；不足时启动日志会记录 `geo_asset_missing` 或 `geo_asset_truncated`，提醒分流可能不完整。
- `/etc/honk/system.dae` 仍作为兼容 conffile 安装，但当前 `config.dae` 不 include 它；其中关于内置下载源的注释只说明核心自带列表，实际配置不写下载 URL。启动迁移会从 `/etc/honk/system.dae` 中移除旧版写入的 Loyalsoldier 源块（只处理脚本自己写的格式，并保留校验失败时的回滚）。

### 两条更新路径

当前树中有两套独立的地理数据更新路径，**不能假定它们同源、同顺序或得到相同字节**：

| 路径 | 入口与实现 | 来源 | 写入与校验 | 触发方式 |
|---|---|---|---|---|
| LuCI 路径 | Maintenance 页面的 Geo 卡片；`/usr/share/luci-app-honk/update-geo.sh <geoip\|geosite>` | UCI `honk.main.geoip_url` / `geosite_url`；默认 Loyalsoldier 的 GitHub release 最新文件 | 直接写 `/usr/share/v2ray/`；检查文件大小 ≥ 65536 字节且首字节为 `0a`，**没有 sha256 校验和核心分类校验**；使用 `/tmp/openwrt-geodata.<type>.lock` 共享锁（超过 300 秒视为过期），日志 `/tmp/luci-app-honk.<type>.log` | 手动点击 Update，或由 `geo-cron.sh` 定时调用 |
| Doona/核心路径 | Doona 面板的地理数据更新，走核心自己的 API（如 `/api/v1/geodata/update`） | 核心内置的源列表（当前核心默认指向 MetaCubeX `meta-rules-dat` 的镜像列表），或在 Doona 中另行配置的来源；与本树 UCI 的 `geoip_url`/`geosite_url` 没有同步逻辑 | 由核心下载、校验并替换共享目录中的文件；核心会检查新文件是否包含当前配置用到的全部分类，失败时保留旧文件并报 `asset_validation_failed` | 在 Doona 面板中手动触发，或由核心自身的机制触发 |

LuCI Geo 卡片的来源下拉提供 Loyalsoldier（保持 UCI URL 为空，实际默认地址由 `update-geo.sh` 决定）、v2fly 和 Custom。脚本默认优先直连 GitHub，失败时回退到 `https://gh-proxy.com/<原 URL>`；如果用户填写了 `github.com` 以外的自定义 URL，不会套用该回退。更新完成后会 reload 正在运行的 `honk-core`，并 reload `daed` 或热重载 `dae`。

自动更新由 `geo-cron.sh` 管理：Maintenance 页面保存来源和频率时，若选择 Daily/Weekly 就执行 `geo-cron.sh enable`，选择 Disabled 就执行 `geo-cron.sh disable`。

- `enable` 写入 `/etc/crontabs/root`：Daily 为 `17 4 * * *`，Weekly 为 `17 4 * * 0`（均为周日/每日 04:17），执行 `update-geo.sh geoip; update-geo.sh geosite`，并启用、重启 `cron`；
- 同时尝试在 `/etc/honk/config.dae` 没有 `assets {}` 块时追加 `assets { geodata { auto_update: false } }` 并校验；若此时核心正在运行，再后台重启一次核心（默认配置已经含该块，通常不会改写文件）；
- `disable` 只删除 crontab 中的对应条目并重启 `cron`，不会重新打开核心内置的自动更新。

由于两条路径的来源和校验逻辑不同，切换或混用更新入口后文件内容可能变化；更新地理数据后应以核心启动校验和实际分流结果为准。

### 分类校验与审计

核心替换地理数据前要求新文件包含配置规则引用的所有 geosite/geoip 分类；缺少分类会导致 `asset_validation_failed`，旧文件保留，并可能让 Doona 的手动更新持续失败。`tools/honk-audit.sh` 会同时用 MetaCubeX 与 Loyalsoldier 两个来源检查配置里用到的分类是否存在；种子文件缺少某些分类时只给出提示（对应规则在首次成功更新前不会命中）。

## Vantage 主题与仪表盘

Vantage 在本树中以五个独立包原样收录，当前全部为 `1.5.2-r1`，对应上游 tag `v1.5.2`（commit `a57525fe9173e34999e7c04005c45a30f5198092`）。主题包许可为 `GPL-3.0-or-later OFL-1.1`，其余包为 `GPL-3.0-or-later`。上游的 `luci-app-vantage-aps`（SSH 配对额外接入点）**没有收录**，因为它是按接入点部署的可选组件，不属于固件默认集成范围。

| 包 | 作用与当前实现 |
|---|---|
| `luci-theme-vantage` | 主题本身（`/www/luci-static/vantage`），包含图标栏、面包屑、Ctrl+K 搜索、明暗模式、调色板/自定义颜色、移动端底栏等；外观设置保存在 `/etc/config/vantage_theme` |
| `luci-app-vantage` | 实时只读仪表盘，作为 `admin/dashboard` 首页；设备名与端口别名保存在 `/etc/config/vantage` |
| `luci-app-vantage-traffic` | 实验性附加包：显示共享同一路由器端口的设备流量，数据来自内核 conntrack；状态只放内存 `/var/run/vantage-traffic`，不改防火墙、sysctl，不起服务也不写配置文件；依赖 `luci-app-vantage (>=1.5.2)`，**不以 `kmod-nf-conntrack` 为包依赖**（缺少 conntrack 表时返回无数据） |
| `luci-app-vantage-tailscale` | 只读 Tailscale 磁贴：服务 `vantage-tailnet`，读取 `/var/run/tailscale/tailscaled.sock`，发布 ubus 对象 `vantage.tile.tailnet`，ACL 组 `vantage-tile-tailnet`；不安装 Tailscale，也不修改 Tailscale 配置，依赖 `luci-app-vantage (>=1.5.2)` |
| `luci-app-vantage-updater` | `System -> Vantage Updates` 页面（`admin/system/vantage_updater`），按系统包管理器（apk/opkg）升级已安装的 `luci-(theme\|app\|i18n)-vantage*` 包；仅使用管理员专用 ACL `luci-app-vantage-updater`，状态位于 `/var/run/vantage-updater`；不是通用包管理器 |

### 默认主题与选择

种子配置 `config/honk-doona.config` 和 `friendlyarm_nanopi-r5s` profile **都不选择 Vantage**。需要时在 `.config` 中选中对应 `CONFIG_PACKAGE_...=y`（见[本地构建](#本地构建)）。

主题包自带 `/etc/uci-defaults/30_luci-theme-vantage`：它会注册 `luci.themes.Vantage`，只有在**全新安装**且主题条目原本不存在时（`PKG_UPGRADE != 1` 且 `new=1`）才把 `luci.main.mediaurlbase` 设为 `/luci-static/vantage`。因此首次装好后默认使用 Vantage，升级或重装不会覆盖管理员已经选择的主题；也可在“系统 → 语言和风格 → 主题”手动切换。卸载主题包时 `postrm` 会把 LuCI 切回 Bootstrap 或其他已注册主题。

启用中文语言时对应的五个翻译包为 `luci-i18n-vantage-theme-zh-cn`、`luci-i18n-vantage-zh-cn`、`luci-i18n-vantage-traffic-zh-cn`、`luci-i18n-vantage-tailscale-zh-cn`、`luci-i18n-vantage-updater-zh-cn`。

### 当前版本的主要变化

- **1.5.0**：客户端详情的 Wi-Fi 步行测试（Walk test）；无线硬件卸载后的 Wi-Fi 速率回退统计；折叠侧栏悬停展开选项；八套浅/深色调色板与自定义颜色；网络路径中的代理套件只读探测；Support summary 摘要；Vantage Updates 一次最多检查 42 个相关包；移动端布局改进。
- **1.5.1**：折叠侧栏下悬停 Network 可直接访问子页面；多 WAN 场景跟随实际生效的默认路由。
- **1.5.2**：实验性 uplink 负载均衡 provider 接口（`vantage.uplink.<id>` / `vantage-uplink-<id>` ACL）；配对接入点的近期漫游记录（属于未收录的 `aps` 包）；共享 WAN/LAN 端口在 flow offload 下分方向校验速率；固定页面可拖动排序；增加 ShellCrash、PassWall、PassWall 2 检测；侧栏图标覆盖更多页面；trunk VLAN 稳定性修复；宽屏默认布局中 WireGuard/UPnP 占三列；AmneziaWG 隧道识别；Proton2025 Temperature 页面兼容样式。

### 更新到新版

以下命令把五个包一起更新到 `v1.5.2`（改版本时同步替换 `v1.5.2`；不要漏掉更新器 `luci-app-vantage-updater`）：

```sh
git clone --depth 1 --branch v1.5.2 https://github.com/anothaDev/luci-theme-vantage.git /tmp/vantage
rm -rf package/luci-theme-vantage package/luci-app-vantage package/luci-app-vantage-traffic package/luci-app-vantage-tailscale package/luci-app-vantage-updater
cp -a /tmp/vantage/luci-theme-vantage /tmp/vantage/luci-app-vantage /tmp/vantage/luci-app-vantage-traffic /tmp/vantage/luci-app-vantage-tailscale /tmp/vantage/luci-app-vantage-updater package/
chown -R openwrt:openwrt package/luci-theme-vantage package/luci-app-vantage package/luci-app-vantage-traffic package/luci-app-vantage-tailscale package/luci-app-vantage-updater
```

更新后阅读上游 `CHANGELOG.md` 与 `docs/` 中的说明，并运行完整审查（第 11 项会逐字节比较五个包、执行 security/unit 测试）。本树没有 `luci-app-vantage-aps`，不需要复制该目录。

## 审查与维护

### 每次更新后的审查

取上游版本、合并并编译固件后，**必须运行审查脚本**，它是更新流程的最后一步：

```bash
bash /home/openwrt/immortalwrt/tools/honk-audit.sh
```

当前脚本包含 11 项检查：

1. 工作树是否干净、属主是否为 `openwrt`，并打印当前分支与 HEAD；
2. 上游最新发布 tag 与当前 `honk`/`luci-app-honk` 版本、`CORE_COMMIT` 的差异；
3. 当前核心 pin、Doona 归档、`HONK_SOURCE_TAG` 是否与上游 `ci/pins.env` 一致，以及哈希格式是否完整；
4. 本树本地层文件和关键设计是否仍在（GPL 许可、共享 geo 目录软链、db 默认模式等）；
5. 相对上游发布 tag 的本地文件差集是否与白名单一致；
6. 在上游发布树副本中运行上游 `scripts/check.sh` 与 `scripts/verify-source-assets.sh`（独立重新下载并校验 sha256）；
7. 检查核心二进制仍包含本树依赖的接口/字符串（如 `--store`、Clash API 限制、地理数据相关表名、`HONK_VMLINUX_BTF` 等）；
8. 比较本树配置键与上游配置键及核心二进制中的字段，防止未知键导致核心拒绝整份配置；
9. 将当前 Doona 面板与上一个上游发布比较，判断是代码变化还是仅重发；
10. 检查本地构建产物：镜像 sha256sums、manifest 中的包版本、内核 `.BTF` 段及镜像内的本地脚本；
11. 将五个 Vantage 包与上游最新 tag 逐字节比较，并执行相关 security/unit 测试（需要可用的 `node`，缺失时跳过并给出警告）。

退出码为 `0` 表示通过，`1` 表示存在 FAIL（不要刷机），`2` 表示只有 WARN（检查后再决定）。可选参数：

- `--quick`：跳过需要下载或联网的上游检查（适合在已有缓存上快速复核）；
- `--refresh-whitelist`：按当前树相对上游发布重新生成 `tools/honk-audit-local-files.txt`，生成后必须人工查看 diff 再提交。

白名单 `tools/honk-audit-local-files.txt` 当前共 **14 个文件**：`honk` 包下的 `LICENSE`、`Makefile`、`files/90-honk-boot`、`files/config.dae`、`files/control.sh`、`files/honk.config`、`files/honk.init`、`files/maintenance.sh`、`files/system.dae`，以及 `luci-app-honk` 包下的 `LICENSE`、`Makefile`、`htdocs/luci-static/resources/view/honk/overview.js`、`root/usr/libexec/rpcd/honk`、`root/usr/share/luci-app-honk/refresh-index.sh`。

**当前树没有自动运行审查的 cron 任务**：没有“每天自动审查并播报”的机制，更新、合并、编译后需要由维护者手动执行上面的命令。

### 发布与刷机前检查

- 确保最终改动已提交；本地构建的 `version.buildinfo` 和 `SOURCE_DATE_EPOCH` 应指向当前 HEAD，避免固件版本信息落后于提交。
- 核对构建目录中的 `sha256sums`、`*.manifest` 包版本、内核 `.BTF` 段，以及 `/usr/share/honk/control.sh` 等本地脚本确实进入了镜像。
- 升级 `luci-app-honk` 后若页面仍显示旧控件，是因为 LuCI 静态资源缓存按 LuCI 自身版本缓存；浏览器强制刷新（Ctrl+F5 / Ctrl+Shift+R），或执行：

```bash
rm -f /tmp/luci-indexcache* /tmp/luci-modulecache/*
```

`luci-app-honk` 的 `postinst` 也会清理这些缓存并 reload `rpcd`、重启 `uhttpd`；若核心正在运行，安装后还会重启一次 `honk`。若升级涉及中断的维护事务，维护页提供 **Recover the interrupted operation** 入口。

## 历史踩坑附录

- **单配置模型**：上游早期使用 `config.dae` + `system.dae` 双文件；当前 `config.dae` 是完整配置（global、experimental、group、dns、routing），`system.dae` 仅作为不再被引用的兼容 conffile 保留。操作页面和迁移逻辑都不应再把 `system.dae` 当作活动配置。
- **取消首次初始化门槛**：`honk.main.enabled` 初始仍为 `0`，需要用户启动；首次启动的 preflight 会自行适配运行期字段并把 `initialized` 置 `1`，不再需要 LuCI 的初始化表单。LuCI 当前也没有创建管理员表单，管理员由 Doona 首次设置创建；忘记密码使用 Maintenance 的 **Reset administrator**。
- **管理员 WAL 丢失**：管理员记录在 SQLite WAL 中，核心正常退出不 checkpoint；停服务/重置时会 `PRAGMA wal_checkpoint(TRUNCATE)` 并清理 `-wal`/`-shm`，避免升级或掉电后 Doona 与 LuCI 对“是否已初始化”说法不一致。
- **db 模式与 Clash API 互斥**：`--store db` 会拒绝同时存在 Clash API，启动前会剥离 Clash API 配置块；需要 Clash API 时切换到 `file` 模式。
- **cgroup 内存委派**：OpenWrt 默认不委派内存控制器，Doona 的 cgroup 栏因此为空。`honk.init` 在启动前按 `根 -> services -> services/honk -> services/honk/main` 逐级写入 `+memory`，并预先创建实例 cgroup；内核没有 memory 控制器或未挂 cgroup2 时静默跳过，不影响启动。
- **`kernel argv capture unavailable; using thread comm`**：这是降级提示而非启动失败。cgroup 程序的 helper 白名单不允许读取 `argv[0]`，核心改用线程 `comm`（15 字节）匹配 `pname(...)`；转发、DNS、订阅等功能不受影响，要恢复完整 argv 需要上游改 eBPF 对象。
- **解析器必须用本机 dnsmasq**：`bootstrap_resolver` 保持 `127.0.0.1:53`。订阅的 `route: direct` 拉取也走该解析器，换成公网 DNS 容易被污染，曾导致订阅 stale、节点为 0、日志出现 `Subscription fetch deadline reached`。
- **地理数据旧方案的废弃**：早期讨论过“面板独占更新、资产目录就是数据目录、软件包文件只当种子、删除 LuCI 地理数据脚本”的方案（相关 PR #46、#48 已关闭）；当前已采用上游的共享目录 `/usr/share/v2ray` 设计。旧的 `/etc/honk` 重复文件由 `90-honk-boot` 合并回共享目录，旧的 `system.dae` 源块由启动迁移清理。早期文档中“面板独占”“LuCI 脚本已删除”“两条路径同源同字节”等说法均已过时；当前 LuCI 脚本与核心内置更新是独立的两条路径。
- **`hostinger` 分类缺失**：配置曾引用不存在的 `geosite:hostinger`，导致核心更新地理数据时持续报 `asset_validation_failed`；改为 `domain(keyword: hostinger)` 后恢复。审计脚本因此增加了“配置引用的分类必须在两个来源中都存在”的检查，种子缺少分类只提示，避免在第一次成功更新前引入新的无效分类。
- **漏提交的 `update.sh`**：上游打包曾漏提交 `honk/files/update.sh`，但 Makefile 会安装它，运行时 `job.sh` 与 `rpcd/honk` 也需要它；本树从 `kenzok8/small` 恢复该文件。
- **升级包时的配置恢复**：`honk` 的 preinst 在升级前把现有 `config.dae`/`system.dae` 快照到 `/etc/.honk-preupgrade`，安装后的 postinst 会恢复；重置配置时旧状态库归档到 `/etc/honk-pre-reset/honk.db.<时间戳>`。
- **升级后的 LuCI 缓存**：静态 JS 可能被浏览器旧缓存占用，必要时硬刷新或删除 `/tmp/luci-indexcache*`、`/tmp/luci-modulecache/*`。
