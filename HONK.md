# Honk + Doona (eBPF transparent proxy) 与 Vantage（LuCI 主题与仪表盘）

This branch (`honk-vantage`) integrates upstream projects directly into the tree,
so they can be built without adding any extra feed: the honk core and the doona panel
(the packages below), and the Vantage LuCI theme with its dashboard (the last section
of this file).

| Package | What it is | Upstream project |
|---|---|---|
| `honk` | eBPF transparent proxy core (dae-compatible), Rust, ships a prebuilt core | [daeuniverse/honk](https://github.com/daeuniverse/honk) — GPL-3.0-only |
| `luci-app-honk` | "doona", the static web UI of honk, packaged as a LuCI app | [Zakkaus/doona](https://github.com/Zakkaus/doona) — GPL-3.0-only |
| `vmlinux-btf` | optional *detached* kernel BTF, a fallback for kernels built without `CONFIG_DEBUG_INFO_BTF` | `kenzok8/small-package` |

The packaging is vendored from `kenzok8/small-package`. Note that `kenzok8/small-package`
never committed `honk/files/update.sh` even though its Makefile installs it and the runtime
needs it (`/usr/share/honk/update.sh` is called by `job.sh` and by `usr/libexec/rpcd/honk`);
the file was restored from the complete `kenzok8/small` repository here.

## Which devices can run it

`honk` is a CO-RE eBPF program, so it needs a kernel with BTF, and the prebuilt cores exist
for three architectures only:

| Architecture | Prebuilt core | Subtargets in this tree |
|---|---|---|
| x86_64 | `honk-core-…-x86_64` | `x86/64` |
| aarch64 | `honk-core-…-aarch64` | `airoha/an7581`, `airoha/an7583`, `bcm27xx/bcm2710`, `bcm27xx/bcm2711`, `bcm27xx/bcm2712`, `bcm4908/generic`, `imx/cortexa53`, `layerscape/armv8_64b`, `mediatek/filogic`, `mediatek/mt7622`, `microchipsw/lan969x`, `mvebu/cortexa53`, `mvebu/cortexa72`, `qualcommax/ipq807x`, `qualcommax/ipq60xx`, `qualcommax/ipq50xx`, `qualcommbe/ipq95xx`, `rockchip/armv8`, `sunxi/cortexa53` |
| armv7-A | `honk-core-…-armv7` | `airoha/en7523`, `at91/sama7`, `bcm27xx/bcm2709`, `bcm53xx/generic`, `imx/cortexa7`, `imx/cortexa9`, `ipq40xx/generic`, `ipq40xx/chromium`, `ipq40xx/mikrotik`, `ipq806x/generic`, `ipq806x/chromium`, `layerscape/armv7`, `mediatek/mt7623`, `mediatek/mt7629`, `mvebu/cortexa9`, `mxs/generic`, `omap/generic`, `rockchip/armv7`, `stm32/stm32mp1`, `sunxi/cortexa8`, `sunxi/cortexa7`, `zynq/generic` |

That is 42 subtargets and 888 device profiles. `honk` is only *offered* on those subtargets —
`package/honk/Makefile` names them in its `DEPENDS` — and on the 32-bit ARM ones the build
stops with a clear message if the CPU turns out to be older than ARMv7-A.

## The kernel must ship BTF

`honk` needs `/sys/kernel/btf/vmlinux` at runtime, and that file only exists when the
kernel itself is compiled with `CONFIG_DEBUG_INFO_BTF=y`. A detached BTF
(`/usr/lib/debug/boot/vmlinux-*`, provided by the `vmlinux-btf` package) does **not**
satisfy that check.

Upstream only builds a BTF kernel for the buildbot:

```
default y if (TARGET_armsr || ... || TARGET_rockchip || ...) && BUILDBOT
```

This branch changes `config/Config-kernel.in` so that **every target that can run honk
builds a BTF kernel by default**, and keeps the full debug info for it
(`CONFIG_DEBUG_INFO_REDUCED` is off there) because `DEBUG_INFO_BTF` depends on
`!DEBUG_INFO_REDUCED`.

`pahole` comes from the tree itself (`tools/dwarves`, pulled in by `select DWARVES`), so no
extra host package has to be installed.

Side effects of the change:

* the kernel image grows by about 4 MB (the `.BTF` section),
* the kernel keeps full DWARF debug info, which makes the kernel build slower and bigger
  in the build directory (the shipped image is not affected by the DWARF part).

## 版本号跟着上游走

包的版本号与上游 [kenzok8/openwrt-honk](https://github.com/kenzok8/openwrt-honk) 的发布
保持一致，**两个包各跟各的版本号**：上游每份发布都带一份 `release-manifest.json`，
里面的 `honk_version` 与 `luci_version` 是分开的 —— 哪个包的内容变了，就只给它升
版本，另一个不动。现在这里是 `honk` `2026.12.04.5-r1` 与 `luci-app-honk` `2026.12.04.6-r1`
（`v2026.12.04.6` **只升了 `luci-app-honk` 包**：导入配置时保留现有订阅、节点与节点原名，
检测重复节点并在替换前把旧配置备份到 `/etc/honk/backup`，地理数据后备镜像从失效的
`ghfast.top` 换成 `gh-proxy.com`，关闭核心内置地理数据更新时给 `config.dae` 加锁，并移除
未使用的 `import_dae` 接口；核心的 pin 仍是 `f7415d0a`（没动），`honk` 包仍是
`2026.12.04.5-r1`（Doona `776d7f2b`，`0.1.0-rc.8`）⇒ 核心归档与 Doona 归档都还是原来那一份，
所以三个 `HONK_HASH_*` 与 Doona 的哈希**都不变**，变的只是面板的脚本、前端与译文）。

面板里的「立即更新」用的清单和 LuCI 的「立即更新」不是同一份：面板在换来源时
会自己写清单，而它的预设把 **raw 地址排在 jsDelivr 镜像前面**（上游 `src/dae/geodata.ts`
里写明 "raw first and then the jsDelivr fastly mirror"）。墙内 raw 不通，核心下到的不是
合法规则集，校验就失败（面板报「新的地理数据文件未通过校验：文件无法解析，或缺少规则使用
的分类。已沿用当前的文件。」）。核心按顺序走清单，**校验失败后不会换下一个镜像**。

所以这棵树只维护一份清单：我们那份（CDN 优先），写在状态库里。开机迁移会写它；面板改过
来源之后，跑一次 LuCI 的「立即更新」也会把它写回去（更新完顺带重启核心 —— 清单是核心启动
时读进去的，只让它 reload 不会重读）。两条路下的字节因此一致。

**下载的出口**：核心从状态库里取地理数据下载走的出口（`geodata.rs` 的
`route(settings, sources)` 取 `sources.effective().download`）。库里没有出口时它按路由规则
走 —— 规则把下载送进 `proxy` 组，组里没有可用节点时更新就停在 `group_unavailable`，面板报
「无法更新」（**不是地址也不是网络的问题**）。所以清单里同时写死出口：直连。CDN 直连可达，
下载不该依赖代理组是否可用。

出口只能写成核心自己写出来的那个形状：`{"download":{"route":{"route":"direct"}}}`（组则是
`{"route":{"route":"group","group":"<名字>"}}`）。核心读这份设置时开了 `deny_unknown_fields`，
路由又是相邻标签的枚举，别的形状会让核心**整份丢掉**（日志：`stored geodata settings are
unusable and ignored; the built-in sources apply`），于是它退回自己内置的清单 —— 第一个地址
是 `raw.githubusercontent.com`，墙内不通，下到的不是规则集，核心再判「未通过校验」。

LuCI 的「立即更新」装完文件后会重启核心：核心记着每个资产文件的哈希，文件换了它就不认
（`asset_conflict`），得让它先看到新文件，面板的下一次更新才走得通。

上游 2026.11.24.1 起的 `check_geo` 会检查地理数据文件是否缺失或小于 4 MiB（截断的规则
集会让分流悄悄出错），启动时记一条日志，面板也会点名哪个文件要重新下载。这一行按我们的
布局改了：上游看的是 `/usr/share/v2ray/*.dat`（他们那里更新就写在那里），我们这棵树的
地理数据层把下载的那份写在**数据目录**里（核心也只读那里），软件包自带的那份只是种子
（`geosite.dat` 2.3 MiB，低于 4 MiB 的门槛），照抄会一直误报。所以这里看数据目录里那份，
没有才回退到种子：下载的那份（11 MiB）通过，只有种子时如实报出来 —— 种子缺的正是规则
用到的分类。这样从上游软件源切换过来
时 apk 看到的是同版本，不会出现「降级」或 world 冲突；我们的改动（面板管理员、
地理数据、存储模式同步等）随上游的每次发布一起重新发布。

版本号说的是「对应上游的哪一次发布」，包里装的是什么由 provenance 记着：上游的
`v2026.11.12.2` 是用它当时的 pin 编译的，这里的同名包带的是更新（也更经得起验证）
的核心与面板。同一个版本号下内容不同，apk 分不出来 —— 所以别把上游的同名包和这里
的包混着装。

## Build it yourself

```bash
git clone -b honk-vantage https://github.com/Hansen1018/immortalwrt-honk.git
cd immortalwrt-honk
./scripts/feeds update -a && ./scripts/feeds install -a

# the target and the device, e.g. the FriendlyARM NanoPi R5S
cat > .config <<'EOF'
CONFIG_TARGET_rockchip=y
CONFIG_TARGET_rockchip_armv8=y
CONFIG_TARGET_rockchip_armv8_DEVICE_friendlyarm_nanopi-r5s=y
EOF

# plus honk + doona and a BTF kernel
cat config/honk-doona.config >> .config

make defconfig
make -j$(nproc)
```

`config/honk-doona.config` is a ready-made seed with `CONFIG_PACKAGE_honk=y`,
`CONFIG_PACKAGE_luci-app-honk=y` and `CONFIG_KERNEL_DEBUG_INFO_BTF=y`; append it to your
own `.config` for any device from the table above.

`honk` and `luci-app-honk` are also part of the default package list of the
`friendlyarm_nanopi-r5s` profile (`target/linux/rockchip/image/armv8.mk`), so they are
selected automatically as soon as that device profile is chosen.

## GitHub Actions

`.github/workflows/build-honk-doona.yml` builds the image on every push to this branch and
attaches it to the run. It can also be started manually from the *Actions* tab, where the
target, the subtarget and the device are **drop-downs**, not free text:

| Input | Options | Meaning |
|---|---|---|
| `target` | 22 | the OpenWrt target (`rockchip`, `x86`, `qualcommax`, ...) |
| `subtarget` | 43 | given as `target/subtarget` (`rockchip/armv8`, `x86/64`, ...) |
| `device` | 780 | the device profile (`friendlyarm_nanopi-r5s`, `generic`, ...) |

The lists are generated from the tree, so a new device profile appears in the dialog
automatically. To refresh them after a tree update:

```bash
make defconfig
python3 scripts/gen-honk-workflow-options.py
```

The workflow checks that the target matches the subtarget and that the device belongs to
it, and prints the valid devices of that subtarget when it does not.

## After flashing

* the web UI is at `http://<router-ip>/cgi-bin/luci/admin/services/honk/`
* `honk` needs the bpffs mounted at `/sys/fs/bpf` (OpenWrt's `/etc/init.d/boot` does that),
  the kernel modules `sch_ingress`, `cls_bpf`, `veth`, `nft_queue` and `nfnetlink_queue`
  (installed by `kmod-sched-core`, `kmod-sched-bpf`, `kmod-veth`, `kmod-nft-queue`) and
  `ip` from `ip-full`.

## 存储模式：导入与修订历史

honk 有两种配置存储模式，由 UCI 选项 `honk.main.store` 决定（默认 `db`）：

| 模式 | 核心启动参数 | 导入 | 修订历史 |
|---|---|---|---|
| `db`（默认） | `honk-core --config /etc/honk/config.dae --store db --data-dir /etc/honk` | 可用 `/api/v1/x-honk/config/import` | 可用 `/api/v1/x-honk/config/revisions` |
| `file` | `honk-core --config /etc/honk/config.dae --data-dir /etc/honk` | 路由返回 `404 capability_not_supported` | 同样返回 404 |

**Doona 面板里的「导入」和「配置修订历史」只在 `db` 模式下存在** —— 文件模式下这两个
路由由核心直接回 404，界面不会显示它们。

`db` 模式的前提（核心会 fail-closed 检查，缺一即拒绝启动）：

- `experimental.native_api.enabled: true`
- `experimental.native_api.config_write: true`
- 一个管理员凭据（面板的首次初始化会通过 `/api/v1/auth/setup` 建立）
- **`--data-dir` 必须与配置里的 `global.data_dir` 完全一致**（这里是 `/etc/honk`）。
  核心会直接比较这两个值，不一致就退出：
  `global.data_dir /etc/honk differs from --data-dir /var/lib/honk`。
  `honk.init` 因此会从配置里读出 `data_dir` 再传给核心；`control.sh`、`maintenance.sh`
  里的 mock 核心也传同一个值 —— Doona 管理员口令存在 `<data_dir>/state/honk.db`，
  两边不一致的话 mock 建好的账号真实核心看不到（面板会一直提示先初始化）。

`db` 模式下的两点变化：

- `/etc/honk/config.dae` 变成**导入用的源树**（导入时会重新读取它），运行中的配置由核心
  托管在自己的状态库（`state/honk.db`）里，每次改动都记为一个修订。LuCI 面板里直接改
  文件的动作不再生效，改配置请用 Doona 面板（`http://<路由器IP>:9527/`）。
- 核心在 `db` 模式下**不运行 Clash API**（此时设置 `experimental.clash_api.external_controller`
  会得到提示），需要 Clash API 请改回 `file` 模式。

回到文件模式（honk 官方的步骤）：

```sh
honk-core config export --out /etc/honk/config.dae --data-dir /etc/honk
uci set honk.main.store='file'
uci commit honk
service honk restart
```

（`config export` 与 `admin reset` 同样受 `--data-dir` 约束，漏掉会报
`global.data_dir ... differs from --data-dir ...`。）

## 存储模式（db）与修订历史

核心有两种存储模式，由 UCI 的 `honk.main.store` 决定（默认 `db`）：

- **切换方式**：LuCI 的「Honk → 设置 → 存储模式」（选「数据库（修订历史）」或「配置文件」，
  保存后自动重启服务）；或者命令行 `uci set honk.main.store=db && uci commit honk &&
  /etc/init.d/honk restart`。
- `/etc/config/honk` 是 conffile，升级固件时会保留旧文件，里面可能没有 `store` 这个键
  （这个键是后来才加的）。缺省时按 `db` 处理，首次启动的迁移脚本也会把它补写进去。
  概览页的「存储模式」一行显示的是**实际生效**的模式（读运行中核心的命令行），
  不一致时会告警；核心跑在 file 模式时还会提示「没有导入与修订历史」。

- `file`：以 `/etc/honk/config.dae` 为准。
- `db`：核心托管配置，`.dae` 源作为**修订**存在 `<data_dir>/state/honk.db` 里。

只有 `db` 模式才提供配置导入与修订历史（file 模式下核心报告
`config_import.available=false`，面板里的导入与修订历史就是灰的）。所以 `honk.init`
会按 UCI 的设置传 `--store db --data-dir <global.data_dir>`（两者必须完全一致，
否则核心直接退出）。状态页会同时显示**配置的**与**实际生效的**存储模式——两者不一致
时会有告警。

**`db` 模式下配置文件不再是配置的来源**：上游的规矩是「有修订在库里时，启动跑的是
库里的活动修订，不再读 `-c`」，「文件改动只有经过 `import`（`replace:true`）才进库」。
也就是说 `db` 模式里配置归**面板**管（面板的导入与修订历史就是干这个的），LuCI 写进
`/etc/honk/config.dae` 的东西不会自己生效；`file` 模式里反过来，配置文件说了算，
面板的导入与修订历史用不了。两种模式可以随时切换（设置页的「存储模式」），切回
`file` 的官方做法是先 `honk-core config export --out /etc/honk/config.dae` 把库里的
内容导成文件。


## 升级固件后面板要求「新建管理员」，LuCI 却一切正常

面板（Doona）问的是**核心**：`GET /api` 里的 `auth.setup_required` 为真时，它就显示
「新建管理员」；LuCI 以前只看 UCI 里的 `honk.main.initialized`（升级固件时这个标记
是保留的），所以两边说法不一致。

管理员记录在核心的状态库里：`<data_dir>/state/honk.db` 的 `admin` 表。**这个库是
SQLite 的 WAL 模式**：建管理员时记录先写进 `honk.db-wal`，要等 checkpoint 才进
`honk.db` 本身。核心退出时不做 checkpoint（实测：SIGTERM 正常退出后 `-wal` 还在，
记录也就只活在那一份 WAL 里）。于是只要 `-wal` 丢了——固件升级动了状态目录、掉电、
清理临时文件——管理员记录就没了，而 `/etc/config/honk` 的 `initialized=1` 还在：
**面板要新建管理员，LuCI 看着一切正常。**

包里的对策：

- **落盘**：`maintenance.sh checkpoint` 做 `PRAGMA wal_checkpoint(TRUNCATE)` 并清掉
  残留的 `-wal/-shm`。建完管理员（`control.sh initialize`）、停服务（`honk.init` 的
  `stop_service`）、重置管理员时都会落一次盘，管理员记录从此在 `honk.db` 本身里，
  `-wal` 丢了也不怕。
- **说实话**：状态接口多了一个 `admin_setup_required`（直接问核心的 `/api`）。管理员
  记录没了时，概览页会给出「面板要求新建管理员」的告警**和建账号的表单**，跟面板
  做同一件事，LuCI 不再装作什么都不知道。
- **能补救**：`initialize` 允许在 `initialized=1` 时重来（管理员还在的话走的是登录
  分支，不会覆盖已有账号），LuCI 的表单就是走这条路。

**为什么 LuCI 页面有时看不到新控件**：LuCI 的静态资源缓存键是 LuCI 自己的版本号
（`luci.js` 的 `?v=`），**不含本包的版本**，所以升级 luci-app-honk 之后浏览器往往
还在用旧的 JS。升级后**强制刷新一次页面**（Ctrl+F5，或清理浏览器缓存）即可；
不想刷新就用上面的命令行入口。

## 上游 v2026.11.18.1：单配置模型与我们的取舍

上游（`kenzok8/openwrt-honk`）在 v2026.11.18.1 换掉了「config.dae + system.dae」两个
文件的布局：`config.dae` 现在是完整配置（global、experimental、group、dns、routing），
`system.dae` 只是一个不再被引用的兼容文件。同一版还带来：

- `honk.main.system_managed`：为 0 时面板一处都不改配置（用户自己拥有它），设置页在自管
  时隐藏表单，给出编辑器与「切回」入口；
- 升级时把升级前的 `config.dae` 与 `system.dae` 存进 `/etc/.honk-preupgrade`，装好后写回
  （新增的 `preupgrade-restore.sh` 与包的 preinst/postinst 钩子）；
- 启动前置检查用 `sqlite3 quick_check` 探状态库，坏了就报 `state_database_corrupt`，让人
  到维护页重置（旧库在重置前归档到 `/etc/honk-pre-reset`）；
- 「修复」按钮不再改写配置，只做校验；设置只写 UCI，配置由面板的 write-system 与
  panel-managed 两个事务来改；
- LuCI 侧删掉了 settings.js（设置并进概览页），菜单里的「设置」变成指向概览页的隐藏
  别名。

我们跟着上游取了这些改动，但有三处按本树的情况改了回来：

1. **存储模式仍是 db**：Doona 面板的「导入」与「修订历史」要 `--store db`（见上面两节）。
   核心拒绝 db 存储模式与 Clash API 同时开（`experimental.clash_api.external_controller is
   set; --store db runs without the Clash API`），会直接退出。所以默认配置模板里不写
   `clash_api` 段，`control.sh` 的 `render_runtime_system` 也只在 file 模式下写它。
2. **`bootstrap_resolver` 仍用路由器自己的 dnsmasq**（上游的模板改成了 1.1.1.1）：订阅的
   `route: direct` 抓取走这个解析器，解析出答案就不再回落到系统解析器，换成公网 DNS
   等于替所有订阅换了 DNS，被污染或劫持的域名会解析到错的地址，订阅就再也拉不到数据。
3. **地理数据那一层原样保留**：`geodata.sh` 与 `control.sh` 里的地理数据段（下载源清单
   写在状态库、CDN 优先、出口默认直连、启动时的清库与补文件）是我们自己的，上游没有。

维护页的「恢复配置」现在把随包那份 `config.dae` **原样**恢复回去（上游怎么写的就怎么
恢复，不渲染运行字段、不改本机直连区块）。原因是首次引导只在配置与随包模板一致时才放行，
恢复出来的必须就是那份文件；运行字段由首次引导自己填，用户重新配置即可。其余配置不留
（重置本来就换掉整个 `/etc/honk`，旧状态库由上游归档到 `/etc/honk-pre-reset`）。

上游那套「settings/repair 直接改写 system.dae」的老流程随单配置模型一起没了：`write_runtime_system`、
`restore_system`、`restore_old_runtime`、`ensure_loopback_system`、`main_has_system_include`、
`clash_system_matches` 这几个函数已经没有调用点，一并去掉。

## 上游 v2026.12.01.1：面板的测速、连通性探测与系统健康卡

上游 v2026.12.01.1 只动了面板（`luci-app-honk`），核心一个字没改（pin 仍是 `f7415d0a`，
Doona 仍是 `776d7f2b`）⇒ 不用重新取核心归档，也不用改任何哈希。新东西全在 LuCI 侧：

- **节点测速**（`node-speedtest.uc`）：对已启用的订阅与手动节点做**并发** TCP 延迟测试，
  给出最快的那一跳。SSR 故意不做（核心不支持 ShadowsocksR）。它是 ucode 脚本、要开
  TCP socket ⇒ **面板多了一个依赖 `ucode-mod-socket`**（连带 `curl`）⇒ 镜像里多了
  `ucode-mod-socket`（很小，一个 `.so`）。
- **连通性探测**（`proxy-check.sh`）：并发测国内与国外两条路（面板顶端那条），逐个目标
  打等级（ByteDance、YouTube 等），另有一个 `flush-dns` 动作。
- **系统健康卡**（`sys-health.sh`）：看内核通道（6.12 stable / 6.6 compat）、BTF 在不在、
  bpffs 挂没挂、nfqueue 支不支持、IPv4 转发开没开、有没有冲突。
- 维护页的**健康卡可以收起/展开**（上游 `a7e5f7a`）：这张卡片太高，维护页要反复滚动
  才看得到上面的包更新与备份；折叠后只留标题行与版本号，展开状态记在 localStorage 里。

这一轮上游**没有碰我们定制过的任何一块**：地理数据那一层（文件仍在 `/etc/honk`、源仍是
Loyalsoldier/MetaCubeX）、概览页的存储模式显示、zh_Hans 与 zh-cn 的翻译、以及「面板
更新完重启核心」那条 post-install 改动，原样保留 ⇒ 合并既没丢上游的东西，也没动我们的
取舍。三个新脚本要能跑，ACL 里得给它们 `exec` 权限（上游加在
`/usr/share/rpcd/acl.d/luci-app-honk.json` 的「文件」段，与我们的地理数据路径改动在
**同一份文件**里 ⇒ 两边都保留）。

审查：`bash tools/honk-audit.sh` ⇒ **0 失败 / 0 警告（PASS）**。上游自己的
`scripts/check.sh` 与 `scripts/verify-source-assets.sh`（独立重新下载 + sha256）在合并后的
树上都过；白名单与树一致（20 个文件）；核心那 15 个接口还在；配置键我们与上游各 38 个、
我们没有多出来的键（核心认得我们每一个）；产物里 `luci-app-honk` 已是 `2026.12.01.1-r1`、
`honk` 仍是 `2026.11.30-r1`，内核仍带 BTF，我们自己的 `geodata.sh` 与 `control.sh` 在镜像里。

## 上游 v2026.12.03：取消「必须先初始化」的门槛

上游 v2026.12.03（#44，一个提交）把「必须先在 LuCI 里完成首次初始化才能启动」这道门槛
去掉了：

- 概览页不再要求先做首次设置（「未初始化」的提示与那条禁用逻辑都删了），服务只要
  「已启用」就能起；
- 开机自启那条路**等最多 15 秒**让 LAN 的 IPv4 出来（网卡起得慢的环境：部分 OpenWrt /
  iStoreOS 之前重启后拉不起服务）；
- 首次启动时控制脚本**自己适配运行期字段**（LAN 接口、监听地址、nfqueue、本地直连），
  **保留用户已有的订阅 / 节点 / 组 / 分流**，然后把服务标成已初始化并设为开机自启；
- 装包即把服务设为开机自启，配置里 `boot_enabled` 的默认值也改成 1；
- `initialize_preflight()` 与 `initialize()` 的判据从「配置与随包模板逐字一致」改成
  「配置由 file 存储拥有」（`config_owner`）—— 上游自己那套判据。

核心的 pin 没动 ⇒ 核心归档与 Doona 归档都还是原来那一份 ⇒ 三个 `HONK_HASH_*` 与 Doona
的哈希都不变，只有两个包的版本号变了。

**我们这一轮把那份表单也删了**：上游删掉「首次初始化」表单之后，我们那份多处理一种情况
（面板报「状态库里没有管理员记录」⇒ 给出建账号的表单）就没有落脚点了 —— 状态库是核心的，
面板是向核心要管理员的，上游自己的页面也不再提供创建入口 ⇒ 于是我们那份表单、那条
「面板要新建管理员」的提示、以及相应的中英文翻译条目**一起清掉**。概览页现在 = 上游
v2026.12.03 的文件 + 我们的存储模式 UI（存储模式那一项、两条存储模式提示、那个格式化
的辅助函数），与上游的差异就只剩这三处。

我们的**存储模式仍是 db**（见上面那两节）、地理数据层原样保留；配置模板里本来就不写
`clash_api` 段（db 模式下核心会拒绝它）⇒ 这一轮的上游改动与我们的取舍不冲突。

## 地理数据：文件在哪、源在哪、为什么以前更新不了

**文件放在共享目录里**（`/usr/share/v2ray/geosite.dat`、`/usr/share/v2ray/geoip.dat`），
honk 通过 `/usr/share/honk/geo*.dat` 的软链指过去 —— Doona、daede、HonkLoom 共用同一份，
闪存上只留一份。

**更新归谁管**：上游 v2026.12.04.2 起是「LuCI 维护页管自动更新、面板保留手动按钮」：

- 配置里写 `assets { geodata { auto_update: false }`，关掉核心自带的定时更新 —— 两套调度器
  同时下载、同时替换同一批文件才会互相覆盖，关掉一套就没事了；
- LuCI 的 `geo-cron.sh enable` 在 crontab 里加一条（每天 04:17，或每周日），并把上面那个
  `assets` 段写进 `/etc/honk/config.dae`（配置里已经有 `assets` 段就不动它），然后重启一次
  核心（`assets.geodata` 只在启动时同步进状态库）；
- LuCI 的 `update-geo.sh` 直接写共享目录，带共享锁 `/tmp/openwrt-geodata.<类型>.lock`，
  写完 reload 核心，让 Doona 记下的 sha256 跟着更新；
- 面板的「立即更新」仍然可用，走核心自己那条路：核心的资产目录就是共享目录，更新原地替换。

**设备上旧的重复副本会被搬回共享目录**：`90-honk-boot` 在启动时把 `/etc/honk/` 下残留的
`geoip.dat`/`geosite.dat`（我们自己那套方案留下的）合并回 `/usr/share/v2ray/` —— 较新的那份
搬过去，旧的删掉，闪存上只留一份。

> 2026-12-04 记一笔：这一段原来写的是我们自己的方案（资产目录 = 数据目录、软件包那份只
> 当种子、LuCI 那套地理数据模块整个删掉、面板独占更新）。上游 v2026.12.04.2 给了另一个答案
> （共享目录 + LuCI 管自动 + 面板保留手动），我们已经换成上游那套：闪存上只留一份地理数据，
> 本地改动少一大截，以后的上游更新也更好合。我们自己的 PR #46（面板独占）与 #48（探针走
> honk DNS）都已关闭。

**源是一个来源，不是几个来源混在一起**：默认那一份（Loyalsoldier/v2ray-rules-dat 的
`jsDelivr` CDN，然后是 `raw.githubusercontent` 这个备用地址），两个地址是**同一个
文件**的镜像，一个不通就换下一个，拿到的始终是同一份规则集。

**CDN 在前、`raw` 在后**：CDN（`fastly.jsdelivr.net`）在墙内直连也通，走代理也通；
`raw.githubusercontent.com` 在墙内是不通的，DNS 还可能被污染 —— 放在前面只会白等
一次超时，走代理时也可能连到被污染的地址。CDN 服务的是同一份文件，它旁边的
`.sha256sum` 也是同一份，校验对得上。设备上库里留着的还是旧顺序（`raw` 在前），
所以启动时会把那份清单换成同一个来源现在的镜像组（来源不变，面板的下拉照样认得出）。

**下载的来源要和规则对着写的那份文件同源**：核心更新时会检查新文件是否定义了规则用
到的每一个分类，缺一个就拒绝那份文件并沿用当前的（面板报「新的地理数据文件未通过校验：
文件无法解析，或缺少规则使用的分类」）。软件包带的是 v2fly 的 domain-list-community 与
v2fly 的 geoip（v2ray-geodata 两个包），规则是对着它们写的，所以默认下载
Loyalsoldier/v2ray-rules-dat —— 同一份 v2fly 数据（外加 `@cn` 这些属性），而且地址
不重定向（v2fly 自己的发布地址会 302，核心不跟随重定向）。

这一点是面板的下拉决定的：它按**来源**（它那边叫 tag：`metacubex` /
`metacubex-lite` / `loyalsoldier`）匹配 —— 两个文件的地址必须都在同一个来源的
地址里，它才认得出是哪个来源。混着两个来源它认不出来，就落回「自定义」，把几个
地址一起塞进去（以前那四个地址就是这么来的）；兜底时还可能换到另一份规则集，分类
对不上，更新会被核心拒掉（面板报「新的地理数据文件未通过校验：文件无法解析，或缺少
规则使用的分类」）。

LuCI 的「Source」下拉里一个来源一个选项：默认（Loyalsoldier/v2ray-rules-dat，和软件包
带的那两份文件同源）、MetaCubeX、自定义。选了哪个来源，写进状态库的就是那个来源的镜像组
（`control.sh geodata-sources`，核心启动时读进去），面板的下拉于是显示同一个来源。

**有两种来源我们不用**（下拉里没有，选到了也改用默认那一份）：

- **MetaCubeX 精简版**：那份文件缺少规则用到的分类（`apple-cn`、`category-*` 等），
  核心更新时会拒绝它并沿用当前的文件（`asset_validation_failed`）——面板报的就是
  「新的地理数据文件未通过校验：文件无法解析，或缺少规则使用的分类」。面板自己的
  下拉也标了这一点（选精简版时会提示缺哪些分类）；
- **v2fly**：那个地址是 GitHub release 的下载链接，会 302 重定向，核心不跟随重定向，
  下载必然失败（`http_status_rejected`）。配置文件里不写 geodata 段（核心的配置文件每个文件只能写一个下载地址，
写死一个就没有换镜像的退路 —— 面板的「立即更新」当初就是这么坏的）。校验和按上游
的规则取 `<地址>.sha256sum`（404 就算没校验过，其它错误直接拒绝这次尝试）。

用户在面板里自己设的列表不动（那是他的选择）。LuCI 的 `update-geo.sh` 用同一份
列表、同一个顺序，两条路径拿到的字节相同，就不会再互相覆盖。

**运行时生成的 system.dae 同样不写这一段**（面板接管、修复、恢复都会重新生成这个
文件）。以前生成的那份写死了一个 GitHub 地址并强制直连：地址只有一个，墙内不通就
只剩一次机会，面板的「立即更新」于是停在下载阶段（下载超时）；`route: direct` 还
绕过了路由规则，出口不由用户决定。现在生成的和随包发的那份一致：下载源写在状态库
里（清单里 CDN 在前），出口由状态库里的 `download.route` 决定。

**设备上已有的旧文件会被迁移**：`/etc/honk/system.dae` 是 conffile，升级时保留设备
上那份，于是旧版本写死的那段还在。服务启动时 `control.sh migrate` 把它去掉（只认我们
自己写的那份：写的是别的地址就当用户自己的配置，不动），换掉之后整个配置重新校验，
不合法就换回原来那份。改了文件就清掉状态库里的修订，让核心按当前文件重新导入 ——
db 模式下核心跑的是库里的修订，文件改了不重新导入就不生效。

**库里那份下载源是启动时算一次的**：核心在 `Sources::open` 里按**当前运行的配置**算一次
下载源清单（`seed`），之后一直用它 —— 换句话说，「更新」要等下次启动才生效。db 模式下
核心跑的是状态库里的修订：修订还是旧的时候，库里记着的仍是那个写死的地址，面板的
「立即更新」就只会超时。

`control.sh sync-db` 会发现这种过时状态（库里记着的、来自旧配置文件的地址，当前配置
文件里已经没有了），把核心自己的几张表清掉 —— `head`、`revision`、`listener_secret`：
管理员记录、订阅记录在别的表里，不受影响。核心下次启动就按上游的规矩（「库里没有修订
时，启动会导入 `-c`」）把当前配置文件导入成修订 1，下载源回到内置列表。

`listener_secret` 必须一起清：启动导入会把**文件里**的密钥重新插进这张表，旧行还在就撞
唯一索引，导入失败，核心报 `configuration db: configuration database is unavailable`
直接退出。只在库里、文件里没有的密钥保留 —— 核心不会重插那一条，留着不冲突。核心在跑的
时候不动它的库（清完 `head` 之后核心手里的 head 指着一条不存在的修订），等下次启动再说。

**下载默认走直连**（`assets` 里不写 geodata 段，出口写在状态库的 `download.route`
里，用的是核心自己的那个形状：`{"download":{"route":{"route":"direct"}}}` —— 核心按
`$.download.route.route` 读它，写成别的形状整条记录都会被丢掉）：清单里的地址不需要
代理，CDN 墙内直连也通。走代理要代理组里有能到达的节点，墙内常常没有，面板的「立
即更新」于是卡在下载阶段。

用户在面板的「下载路由」里选过（直连 / 按路由规则 / 指定组）就不动它：那是他的选
择，我们只在库里没有存过出口的时候写一份直连。

**路由规则在的时候同样能更新**：清单里 CDN 在前 —— 直连通，走代理也通（CDN 的域名
在墙内解析正常，代理节点的出口 DNS 不会被污染）；核心下载失败时会换下一个地址，所
以面板选「按路由规则」时更新同样能完成。

**下载要一个能用的解析器**：直连下载主机名 URL 只走 `global.bootstrap_resolver`，
没有系统解析器回退。这里用路由器自己的 `127.0.0.1:53`（dnsmasq），它永远可达，
答案与系统解析器一致。

## 面板与 LuCI 的两条地理数据路径

面板里的「立即更新」走核心自带的 API（`POST /api/v1/geodata/update`），LuCI 里的「更新」
走 `update-geo.sh`。两者下载**同一个源**、装到**同一个目录**（数据目录），拿到的字节
相同，核心会判定「内容一致」而不重复覆盖，**两边不会互相干扰**。

源是上面那一份（Loyalsoldier 的两个镜像地址：CDN 在前、`raw` 备用）：配置里不写
下载源，列表写在状态库里，LuCI 脚本用同一份地址、同一个顺序（一个不通就换下一个）。
用户在设置页选了别的来源时，两条路都用那个来源的镜像组；填了自己的 URL 时，核心按
选了别的来源时，两条路都用那个来源的镜像组；填了自己的 URL 时，核心按配置优先，
LuCI 脚本也优先用它。

源必须是「文件与 `.sha256sum` 自洽」的镜像：校验和对不上时核心会拒绝替换并沿用当前
文件，面板报的是「新的地理数据文件未通过校验：文件无法解析，或缺少规则使用的分类」。
校验和按上游的规则取 `<地址>.sha256sum`（404 算没校验过，其它错误直接拒绝这次尝试）。

**这里必须用本机解析器，不能换公网上的 DNS。** 订阅的 `route: direct` 抓取同样走这个
resolver，而且它一旦解析出结果就不再回落到系统解析器（只有失败或空结果才回落）。换成
公网 DNS 等于替所有订阅换了 DNS：被污染或劫持的域名会解析到错的地址，订阅就再也拉
不到数据。实测（真实核心 + 假 resolver）：配了它之后订阅 `status=stale`、节点为 0、
日志是 `Subscription fetch deadline reached`；去掉它同一个订阅立刻正常。

LuCI 侧在装进文件系统之前做两道检查：先比对发布的 `.sha256sum`，再让**核心**用候选文件
编译一遍当前配置 —— 只有核心能判断「文件能不能解析、规则用到的分类齐不齐」。

## 面板的 cgroup 一栏：为什么以前是空的

面板概览里的「cgroup 已用 / cgroup 上限 / cgroup 范围」来自核心的遥测：核心读**自己所在
那个 cgroup** 的 `memory.current`、`memory.max`、`memory.events`。这三个文件只有在内核把
`memory` 控制器**委派到那个 cgroup** 时才存在，而 OpenWrt 自己不委派任何控制器（整机
没有任何地方在启动时写过 `cgroup.subtree_control`；只有 procd 创建容器时才会写）。于是
核心读不到，读不到就没有 `cgroup` 这个能力项（能力接口里没有 `cgroup.current_bytes`），
面板就把这一栏藏了起来。

包里补上了这一步（`honk.init` 的 `honk_cgroup_delegate_memory`，服务启动前跑一次）：

- 委派的链条是 `根 -> services -> services/honk -> services/honk/main`。procd 把每个服务
  实例放在 `/sys/fs/cgroup/services/<服务>/<实例>`，honk 的实例名是 `main`；
- **实例 cgroup 由包先建好**：procd 要等实例起来才建，那时已经来不及委派了；
- 控制器只对 `cgroup.subtree_control` 里打开的那一级**以下**的子 cgroup 生效，所以要从
  根往下逐级写；
- 根 cgroup 不受「cgroup 里有进程就不能开控制器」的限制（内核文档
  `Documentation/admin-guide/cgroup-v2.rst`：「The root cgroup is exempt from this
  restriction」），所以即使 procd（PID 1）就在根 cgroup 里，这一步照样成立 —— 实测在有
  100 多个进程的根 cgroup 上写 `+memory` 是成功的；
- 内核没编译 `memory` 控制器、或者根本没挂 cgroup2 时，这一步什么都不做，服务照常起。

委派之后核心的遥测就有数据了：`/api/v1/runtime/memory` 里出现
`"cgroup":{"current_bytes":…,"scope":"service"}`，能力接口里出现 `cgroup.current_bytes`，
面板的 cgroup 一栏随之出现。「cgroup 范围」显示「本服务」，是因为实例 cgroup 的
`cgroup.procs` 里只有核心自己一个 pid。

## `kernel argv capture unavailable; using thread comm`

核心日志里的这行是**降级提示，不是启动失败**。

`pname(...)` 规则要匹配完整的 `argv[0]`，honk 于是让 **cgroup 程序**去读调用者任务的
`mm->arg_start`。而内核给 cgroup 程序的 helper 白名单
（`kernel/bpf/cgroup.c` 里的 `cgroup_current_func_proto`）只放行
`bpf_get_current_uid_gid`、`bpf_get_current_pid_tgid`、`bpf_get_current_comm`、
`bpf_get_cgroup_classid`、`bpf_current_task_under_cgroup`；
argv0 那条路需要的 `bpf_get_current_task`、`bpf_probe_read_kernel`、
`bpf_probe_read_user_str`、`bpf_loop` **都不在白名单里**，验证器因此直接拒绝那个程序，
honk 就退回用线程的 `comm`。

上游自己知道这件事：代码注释写着「有些内核全局认识这些 helper，却拒绝 cgroup 程序使用」，
路由参考文档也把 `comm` 回落写成了既定行为 ——「当运行期 BTF 偏移量或内核可安全提供的
argv 访问不可得时，cgroup 钩子改用调用线程的 `comm`」。

实际影响：

- `pname(...)` 规则**照常工作**，只是匹配对象从 `argv[0]` 的 basename 变成 15 字节的线程名
  （只有名字超过 15 字节、或进程自己改过名时才有差别）；
- 转发、DNS、订阅以及其它功能都不受影响。

包层面无法关掉它：探测逻辑在预编译核心自带的 eBPF 对象里，而内核的 helper 白名单不是包能改的。
要拿到真正的 `argv[0]`，需要上游改动（cgroup 程序里只取 pid、`argv[0]` 交给用户态解析，
或者把读取挪到白名单允许的程序类型里），并配套重编 eBPF 对象。

包能保证的是这个条件的另一半：**BTF 侧是齐的** —— 我们的内核带完整 BTF，
`task_struct.mm` 与 `mm_struct.arg_start` 都能解析出来，honk 的 `process_name::detect`
拿得到偏移量。

## Vantage：LuCI 主题与仪表盘

固件里集成了 [Vantage](https://github.com/anothaDev/luci-theme-vantage)（作者 anothaDev，
GPL-3.0-or-later）：一套 LuCI 主题（图标栏、面包屑、Ctrl+K 搜索、明暗主题、手机端底栏）
和一个只读的实时仪表盘（上线状态、CPU/内存/无线/客户端、实时流量、防火墙概览）。

这些包**原样**放在 `package/` 里（上游 v1.3.0，commit `b166c48591c`，文件与上游逐字节
一致）：

| 包 | 作用 |
|---|---|
| `package/luci-theme-vantage` | 主题本身（`/www/luci-static/vantage`） |
| `package/luci-app-vantage` | 仪表盘（登录后的首页 `admin/dashboard`） |
| `package/luci-app-vantage-traffic` | 流量磁贴的附加包（内核连接计数） |
| `package/luci-app-vantage-tailscale` | Tailscale 磁贴的附加包（1.3.0 起，**这个分支收了**） |

用「放进树里」而不是加 feed：`feeds.conf` 与 `.config` 都不进 git，feed 的写法在这个
分支里留不下来；放进 `package/` 才能随分支一起走，编译时也不必再联网取一次。

**默认就是它。** 主题包自带 `/etc/uci-defaults/30_luci-theme-vantage`：首次启动时把
`luci.themes.Vantage` 注册进 LuCI，并在它是新条目时把 `luci.main.mediaurlbase` 指到
`/luci-static/vantage`。`/etc/uci-defaults/` 按文件名排序执行，`30_luci-theme-bootstrap`
排在 `30_luci-theme-vantage` 前面（先把自己设成 bootstrap），主题包的脚本随后无条件
改写 ⇒ **最后落在 Vantage 上**。升级固件后这脚本同样跑一次，所以老设备刷完新固件直接
就是新主题；也可以在「系统 → 语言和风格 → 主题」里手动切。

简体中文翻译一起编进来：`luci-i18n-vantage-theme-zh-cn`（主题）与
`luci-i18n-vantage-zh-cn`（仪表盘）。

**更新到上游新版本**（把下面的 `v1.2.2` 换成目标版本）：

```sh
git clone --depth 1 --branch v1.2.2 https://github.com/anothaDev/luci-theme-vantage.git /tmp/vantage
rm -rf package/luci-theme-vantage package/luci-app-vantage package/luci-app-vantage-traffic package/luci-app-vantage-tailscale
cp -a /tmp/vantage/luci-theme-vantage /tmp/vantage/luci-app-vantage /tmp/vantage/luci-app-vantage-traffic /tmp/vantage/luci-app-vantage-tailscale package/
chown -R openwrt:openwrt package/luci-theme-vantage package/luci-app-vantage package/luci-app-vantage-traffic package/luci-app-vantage-tailscale
```

上游 1.1.x 带来的变化：搜索（Ctrl+K 或 `/`）现在也能找到客户端（按名字、MAC、地址）、
无线与网络；新增 WireGuard 磁贴（列出对端、最后一次握手距今多久、它们的流量）与端口磁贴
（每个网口的链路、协商速率、流量和错误计数）；纯有线设备也有「流量排行」了；命名过的设备
离线后不再从客户端列表里消失（新增离线筛选，列出未连接的已命名设备）；流量单位可以在
「外观」里改成 Bytes/s（卡片、图表、客户端行、流量排行一起跟着变，链路和 Wi-Fi 速率仍是
比特率，因为那是协商速率不是流量）；登录页从 HTTP 跳 HTTPS 的行为可以关掉
（`uci set luci.main.vantage_https='stay'` 后 `uci commit luci`）。

上游 1.2.0 带来的变化：仪表盘的 rpcd 插件需要的两个 ucode netlink 模块加载不进来时（别的
发行版的 feed、厂商固件），以前可能让 rpcd 崩掉、连 LuCI 登录都不行；现在插件先加载这两个
模块，失败只影响仪表盘的数据（24.10 与 25.12 本来就不受影响）。接在配对接入点自己某个网口
上的设备，现在显示接入点在那里计到的速率。别的包可以给仪表盘放一块只读磁贴（实验性；按
对方自己的权限可见，磁贴名旁边带对方的包 id）。

上游 1.2.1 带来的变化：仪表盘的上行卡片里，如果设备上的 LAN 用了 VLAN（`eth0` 旁边还有
`eth0.3`：交换机的主口，或一口跑所有东西），上行端口原来上下行显示同一个速率 —— 内核把那些
VLAN 的流量也算在这个设备上，于是每个方向都读成「下载 + 上传」。现在仪表盘的上行卡片、图表
和网络路径把这些 VLAN 的速率从网口自身摘掉（设备详情里的开机以来计数仍是设备自己的）；开了
软件流量卸载时上传是对的，下载仍含上传（内核不统计已卸载连接在 VLAN 设备上带来的流量）。
Wi-Fi 这一侧：靠各网络的密码（或 RADIUS）分到各自 VLAN 的客户端，现在会被列在那个网络下面
（hostapd 把它们放在该 VLAN 的接口上，以前仪表盘和 LuCI 的无线页都看不见）；仪表盘也去问这些
接口，客户端详情里带上接口名，流量算到对应网络和它的无线。配对的接入点：接入点自己为每个网络
建的桥接地址以前会被当成多出来的有线客户端，现在接入点自己报这些地址，路由器把它们排除，
接入点那一行写明有几个、详情里列出地址；路由器自己的 VLAN 是独立设备时（`eth0.1`、`eth0.3`），
接入点在别的 VLAN 上的客户端也归到那个接入点下（以前算成路由器的有线主机）。**接入点那边
也要装 1.2.1** 才认这些。端口磁贴与 LuCI 的端口状态：窄单元格里的错误数与丢包数原来会在
最后一个词前断行（中文在任何接近最小的宽度下都会），现在在标签与计数之间断；LuCI 端口状态里
的计数器与单位不再拆行。

上游 1.2.2 带来的变化：mesh（网状组网）的另一个节点原来被当成无线客户端列出来并计数，
现在它带「Mesh peer」标签，网络的路径与搜索里把它算作 peer：peer 不再计入设备或射频的
客户端数，不进「流量排行」，也不进信号检查的客户端计数（信号弱的仍然会警告）。配对接入点：
接入点的上行设备带多个 VLAN 时（`eth0.1` 旁边还有 `eth0.3`），它以前只知道自己那个网络里的
上行，把别的 VLAN 上听到的东西（别的接入点的桥、那些网络里的每台主机）当成自己的有线主机
上报 ⇒ 路由器看到同一个地址有两份声明就都不采信，那些桥就一直挂在那儿、互相标着「在另一个
接入点后面」。现在接入点把上行设备的其他 VLAN 排除掉，自己的地址在别的接入点把它列为有线
主机时仍然站得住（**接入点那边也要装 1.2.2**）。安全：Dropbear 可以有多个 listener，每个都能
带一个登录就跑的命令（`ForceCommand`）—— 那个命令会替掉密钥限定的那个命令。附加包以前只查
第一个 listener，于是配对的路由器的密钥会在接入点上以 root 跑那个命令，而不是那份只读的报告；
现在按配置与运行中的状态把所有接受 root 登录的 Dropbear 都查一遍，有这种命令就不放路由器进来
（**这个分支没收 `luci-app-vantage-aps`，所以这条与我们无关**）。防火墙概览：以前靠 masquerade、
wan 名与 IPv4 默认路由找「外网那一侧」，有独立的 IPv6 上行（隧道之类，在另一个 zone 里、名字也
不同）时，它可能说「什么都没开」，而那个 zone 其实是全开的 —— 现在 IPv6 默认路由所在的接口
也一起查。仪表盘布局：宽卡片上方那块矮卡片原来留了一块空白，现在它拉到与宽卡片齐平。

上游的 `luci-app-vantage-traffic`（1.2.0 起，实验性）这个分支**收了**：共享路由器某个网口
的设备（交换机后面、或没配对的接入点后面）在仪表盘上按设备显示流量 —— 数据来自内核的连接
计数，所以是「经过路由器的流量」，不是同一网段里设备之间的流量；它不加防火墙规则、不改
sysctl、不起服务、不写配置文件，状态放在内存里的 `/var/run/vantage-traffic`。它读
`/proc/net/nf_conntrack`，所以内核要有 `kmod-nf-conntrack`（我们镜像里本来就有 ✓）。依赖
方向是 add-on → app（它要 1.2.1 或更新的仪表盘），所以仪表盘本身没有它也照常工作。

上游另一个附加包 `luci-app-vantage-aps`（1.1.0 起，把别的 OpenWrt 路由通过 SSH 配对后并进
仪表盘）这个分支**没有**收：它要在每个接入点上单独装，是部署选择而不是固件的一部分。

**不想要它**：把 `.config` 里的 `CONFIG_PACKAGE_luci-theme-vantage` 与
`CONFIG_PACKAGE_luci-app-vantage` 去掉（`make defconfig` 后再编译）即可；
Tailscale 磁贴不要就把 `CONFIG_PACKAGE_luci-app-vantage-tailscale` 去掉；主题包的
`postrm` 会把 LuCI 切回别的已注册主题，不会留下一指向不存在主题的配置。

上游 1.2.3 带来的变化：老式（swconfig）交换机上 WAN 开着软件流量分载时，内核只把一部分
流量记在 WAN 那个设备上，1.2.1 只能把上传算对（下载里还混着上传）⇒ 现在仪表盘改读那个
交换机端口**自己的**计数器（`swconfig … get mib`，只读），上下行速率都是端口自己的（适用：
WAN 在交换机的 WAN 口上、该口没有别的 VLAN、驱动给字节计数器；Atheros 交换机还要开计数
器轮询）。主题自带**等宽字体**（JetBrains Mono，SIL OFL，Latin + 西里尔共 25 kB，不带代码
连字 ⇒ 日志里的 `->` 还是两个字符）⇒ 日志框、定时任务、Diagnostics 这些框在每台设备上都是
等宽的，不再退化成系统自己的字体；主题脚本里去掉了 Safari 16.2/16.3 不支持的 lookbehind
（那种浏览器以前整个脚本读不出来 ⇒ 连菜单都没有）。字段说明里带控件时不再被折成一行切一半
（Passwall2 的「检查更新」那几行以前就是这样）。仪表盘在**没有网桥**的网络上（`lan` 直接
配在 `eth0` 上，x86 上常见）也列得出有线设备：从内核的邻居表（ARP / IPv6 ND）里取路由器
五分钟内确认过的设备，带端口、网络、名字与地址。

⇒ 主题的许可证因此多了一项：`GPL-3.0-or-later OFL-1.1`（字体是 OFL，`NOTICE` 里写明）。

上游 1.3.0 带来的变化：新增**可选**附加包 `luci-app-vantage-tailscale`（Tailscale 磁贴：
状态、在线对端、健康告警数、DERP 区域、子网路由、在用的出口节点、在线设备的 IPv4/IPv6；
只读，root 跑，向 tailscaled 只发一个请求、不转交登录链接与密钥）⇒ **这个分支收了**（1.3.0
之后加进来的：`tailscale` 守护进程本来就在固件里，这个磁贴只读它的状态 ⇒ 白捡一个磁贴；
`luci-app-vantage-aps` 仍然**不收**：那个要把别的路由 SSH 配对进来，是部署选择而不是固件
的一部分）。仪表盘新增
**UPnP 磁贴**（读 LuCI 自己的 UPnP 状态，列出设备通过 UPnP IGD / PCP / NAT-PMP 打开的
IPv4 端口映射：设备名、协议与端口、客户端描述、剩余时间；我们镜像里没装 LuCI 的 UPnP
应用 ⇒ 这块会说「现在没有 IPv4 端口映射」，不影响其它磁贴）。**网络通向自己的端口**，
客户端按网络分组（客户端列表按「网络」列排序时按网络分组，标题带该网络上的地址与设备
数；配对接入点的客户端归到它地址所在的那个网络）。客户端速率**每 2 秒**刷新成为一个选项
（「外观」里可改，默认仍是 5 秒；省电模式会把它关掉；交换机芯片端口与配对接入点各走各的
节奏）。流量附加包**不再把暂停期间算进平均**（隐藏标签页之后的第一次读数从头开始，
第一次是基线、下一次才给出速率）。Qualcomm 厂商固件（qcawificfg80211 无线）上 Wi-Fi
客户端流量不再是 0（那个驱动不答带计数器的站点列表，仪表盘改为逐个站点去问计数器；
这类接口若 Wi-Fi DS 把帧带过主机就仍显示「未计入」）。provider 磁贴可以带一个短列表
（最多 8 行，带「还有 n 项」）。主题保存的布局现在能放 13 块磁贴（原来 12 块）。

⇒ 三个包的**依赖一个字没变** ⇒ 镜像里不增包。

## 每次更新都要审查

取上游的新版本、编译固件之后，**必须跑一遍审查脚本** —— 它是更新流程的最后一步：

```bash
bash /home/openwrt/immortalwrt/tools/honk-audit.sh
```

十项检查：树的干净与属主、我们跟上游的版本差、pin 与上游 `ci/pins.env` 是否一致、
我们这层的文件还在不在、我们相对上游的本地改动清单（白名单）、上游自己的
`scripts/check.sh` 与 `scripts/verify-source-assets.sh`（在合并后的树上跑）、
**核心还认不认我们用到的接口**、**我们配置文件里的每个键新核心是否认识**、
面板的代码是真变了还是只是重发、最后是产物（sha256、manifest 的版本、BTF、我们自己的脚本进没进镜像）。

退出码：`0` = 干净；`2` = 只有警告（看一眼再刷）；`1` = 有失败（**别刷**，先修）。

### 审查盯的是「我们这层 ↔ 上游」之间的接口

上游一改就可能咬人的地方：

- **核心的参数与行为**：`--store db`、db 模式下拒绝 Clash API
  （`--store db runs without the Clash API`）、`configuration database is unavailable`、
  `stored geodata settings are unusable`、`asset_conflict`、`group_unavailable` ——
  我们的脚本按这些字面量判断，核心换了说法我们就会误判；
- **状态库的那几张表**：`geodata_settings`、`revision`、`head`、`listener_secret`、
  `sqlite_sequence` —— 我们的 `control.sh` 直接读写它们，清表清少了核心就起不来；
- **配置文件里的键**：核心对未知字段是严格的（`deny_unknown_fields`），
  我们多写一个核心不认识的键，整个配置就废了 —— 审查脚本拿上游的 `config.dae`
  与核心二进制里的字段名比对；
- **面板**：只换 `SOURCE` 头（同样的版本号、同样的产物字节）是「重发」，
  真改了代码就要读上游的发布说明。

### 白名单

`tools/honk-audit-local-files.txt` 记着我们相对上游的全部本地改动（21 个文件）。
上游动了白名单里的文件 ⇒ 审查脚本报「白名单过期」，提醒人**手工**合并；
合并完确认无误，用 `--refresh-whitelist` 重新生成 —— 生成的 diff 要人看过再提交。

### 审查每天自动跑一次

cron `honk-update-audit` 每天跑一遍，**只在不干净时播报**（上游一发布新版本就会提醒）。
取版本、合并、编译、再审查 —— 这四步缺一不可。

刷完固件记得清 LuCI 缓存：浏览器硬刷新（Ctrl+Shift+R），或
`rm -f /tmp/luci-indexcache* /tmp/luci-modulecache/*`。


### 配置引用的地理分类必须真的存在（面板更新的硬条件）

核心在替换地理数据前会检查「新文件是否包含配置用到的每个分类」，缺一个就
`asset_validation_failed`、旧文件保留 ⇒ **面板的「立即更新」永远失败**。
而运行期只留一句 `geosite code expanded to zero matchers; rule will never
match code="xxx"` —— 那条规则本来就一直没生效，看着一切正常。

踩过的坑：配置里写了 `domain(geosite: hostinger) -> direct`，而任何一份
geosite 数据集（MetaCubeX 的 meta-rules-dat、v2ray-rules-dat）都**没有**
`hostinger` 这个分类 ⇒ 面板更新连续失败。改成
`domain(keyword: hostinger) -> direct`（关键字匹配，不产生分类要求）后，
更新一次就成功了。

所以 `tools/honk-audit.sh` 多了一条检查：配置里用到的每个 geosite/geoip 分类
都必须在两个源（核心默认的 MetaCubeX、面板也提供的 v2ray-rules-dat）里存在，
否则审查直接 FAIL —— 正是它本该在这次踩坑前就拦住我们。种子里缺的分类只提示
（那条规则要等第一次成功更新后才生效）。

## 上游 v2026.12.04.2：探针走 honk DNS、地理数据由面板接管

上游从 v2026.12.03 到 v2026.12.04.2 共四个提交（`9547c07`、`e692038`、`53265f2`、`c0e7bbe`），
**核心二进制与 Doona 归档都没变**（同一个 pin、同一个 hash），变的是仓库自己的脚本与 LuCI：

- 连通性探针改成先向 honk 的 DNS 要地址（`dns.bind` 优先，否则问公网解析器 —— honk 的透明
  53 端口会按配置的路由回答），再 `curl --resolve`；这正是我们 PR #48 提的方案，上游自己做了；
- 地理数据：LuCI 维护页接管「自动」更新（`geo-cron.sh` 写共享的 `/usr/share/v2ray`、带共享锁、
  写完 reload 核心），核心内置定时用 `assets { geodata { auto_update: false } }` 关掉，面板保留
  手动按钮；
- 维护页卡片描述精简；浅色主题跟随 LuCI 的主题变量。

我们这棵树**保留已经在跑的「面板独占」设计**，所以没拿上游那套：不要 `geo-cron.sh` /
`update-geo.sh`（我们已删）、不要 `assets { geodata { auto_update: false } }`（我们靠核心的定时
按面板的源清单更新）、不要 `90-honk-boot` 里「把 /etc/honk 的地理数据搬回 /usr/share/v2ray」
那一段（我们的资产目录就是数据目录）。上游在 `honk/Makefile` 里加的 `/usr/share/honk/geo*.dat`
软链留着 —— 核心查找资产时 `DAE_LOCATION_ASSET` 优先，软链排在后面，对我们无害。

拿过来的：探针修复、浅色主题 CSS、卡片描述精简、`90-honk-boot` 的 `dial_mode` 遗留键清理、
地理数据截断阈值放宽到 64 KiB、`maintenance.sh` 的 `allow_extra` 容错。两条原本指向
「维护 → Geo 数据」的状态提示改成只提 Doona 面板（译文同步）。

固件：`honk 2026.12.04.1-r1` + `luci-app-honk 2026.12.04.2-r1`，审查 0 失败。
