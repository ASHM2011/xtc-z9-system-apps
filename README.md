# 小天才 Z9 系统应用逆向源码 · XTC Z9 System Apps (Decompiled Java)

[中文](#中文) | [English](#english)

> 主仓库（全部 158 个应用）：<https://github.com/ASHM2011/xtc-z9-reverse>
> Main repository (all 158 apps): <https://github.com/ASHM2011/xtc-z9-reverse>

---

## 中文

### 内容

本仓库单独收录小天才电话手表 **Z9（ND01 / `msm8937_32go_nd01`，Android 8.1.0 / API 27）** 的全部 **36 个系统级应用**反编译后的明文 Java 源码。

| 指标 | 数值 |
|---|---|
| 系统应用 | 36 个（`/system` + `/vendor` 的 35 个系统 APK + XTCService `com.xtc.xws`） |
| 明文 Java 文件 | **198,095** 个 `.java`（含应用内置的 AndroidX/OkHttp/RxJava 等依赖库） |
| 源码归档 | 36 个应用归档；13 个单文件 + 23 个分卷应用（共 57 个分卷），合计 978.4 MiB |
| Kotlin / smali 残留 | 0（jadx 将 Kotlin 输出为等价 Java） |
| 代码来源 | `/system`、`/vendor` 的 `oat/arm/*.vdex`（quickened dex）carve + 修复 adler32/sha1 后用 jadx 1.4.7 反编译 |

其中系统桌面 APK 目录名为 `XTCLauncher`，**包名实际是 `com.xtc.i3launcher`**，HOME 入口为 `com.xtc.i3launcher.module.home.view.activity.HomeActivity`，详细分析见 [`docs/SYS_CODE_QUALITY.md`](docs/SYS_CODE_QUALITY.md)。

### 目录结构

```text
.
├── README.md
├── docs/
│   ├── INDEX.md                  # 36 个系统应用索引（包名/版本/java 数/权限/组件/敏感权限）
│   └── SYS_CODE_QUALITY.md       # 小天才系统应用代码质量分析（含 i3launcher 考证）
├── indexes/
│   ├── system_apps.tsv           # 36 个系统应用归档清单（java 数、分卷、字节数）
│   └── code_maps/<应用>.md       # 每个系统应用的入口/组件/包结构/关注类 CODE_MAP
├── sources/
│   └── sys/<应用>.tar.zst        # 每应用一个 zstd 压缩 tar；>20 MiB 分为 .part-00, .part-01 ...
└── SHA256SUMS
```

### 为什么是 `.tar.zst` 而不是直接放 `.java`？

36 个系统应用解压后约 20 万个小文件、十几 GB；GitHub 对单仓库文件数与体积不适合直接承载。因此按应用独立归档：每个归档只包含该应用的 `sources/` 与 `CODE_MAP.md`，解压后即恢复：

```text
sources/<包路径>/.../*.java
```

解压命令（需要 `zstd` 与 `tar`）：

```bash
mkdir -p extracted

# 单文件归档（例如 XTCAlarmClock 是分卷，见下；AppQualitySupervisor 为单文件）
tar --zstd -xf sources/sys/AppQualitySupervisor.tar.zst -C extracted

# 分卷归档（例如 XTCLauncher 共 part-00 ~ part-03）
cat sources/sys/XTCLauncher.tar.zst.part-* | zstd -d | tar -xf - -C extracted

# 解压后查看：
ls extracted/XTCLauncher/sources/com/xtc/i3launcher/
```

- 每个归档顶层目录是 `<应用目录名>/`，内含 `sources/` 和 `CODE_MAP.md`。
- 哪个应用是单文件还是分卷、分卷数量、java 数，见 `indexes/system_apps.tsv`。
- GitHub 上也可以直接阅读 `indexes/code_maps/<应用>.md` 和 `docs/INDEX.md`，无需下载大归档。

### 质量与限制

- 系统应用没有 `classes.dex`，代码来自 `vdex` 中的 quickened dex；carve 后修复校验再用 jadx 反编译，部分 quickened 指令会导致 jadx 输出 `Code decompiled incorrectly` 注释，但类、方法签名与字符串基本完整，文件仍是明文 Java。
- 12 个同时在主仓库 `apps/` 中有更新版本的 XTC 应用（`com.xtc.album`、`bleaddfriend`、`camera.app`、`healthcheck`、`intelligentIdentify`、`moment`、`motion`、`personalcenter`、`sport`、`timememory`、`vassistant`、`videochat`）在本仓库 `sys/` 中是来自系统分区的版本。
- `docs/INDEX.md` 的“源码”列写的是解压后的逻辑路径（`sys/<App>/sources`），对应本仓库归档 `sources/sys/<App>.tar.zst`。
- 本仓库仅包含逆向产物，不包含原始 APK / 分区镜像；原始分区在姊妹仓库 <https://github.com/ASHM2011/xtc-z9-dump-raw>（private）。

### 使用声明

本仓库仅用于个人设备研究、互操作性与安全分析。原始应用、商标与代码版权归小天才及各权利人所有；请勿用于侵权、未授权分发或商业用途，并遵守所在地法律。

---

## English

### Contents

Dedicated repository for the decompiled plaintext Java sources of all **36 system-level apps** from the **XTC Z9 watch (ND01 / `msm8937_32go_nd01`, Android 8.1.0 / API 27)**.

| Metric | Value |
|---|---|
| System apps | 36 (35 `/system` + `/vendor` APKs + XTCService `com.xtc.xws`) |
| Plaintext Java files | **198,095** `.java` files (including bundled libraries such as AndroidX / OkHttp / RxJava) |
| Source archives | 36 per-app archives; 13 single files + 23 split apps (57 parts), 978.4 MiB total |
| Kotlin / smali leftovers | 0 (jadx emits equivalent Java for Kotlin) |
| Source provenance | Carved from `/system`, `/vendor` `oat/arm/*.vdex` (quickened dex), fixed adler32/sha1, decompiled with jadx 1.4.7 |

The launcher directory is named `XTCLauncher` but its package is **`com.xtc.i3launcher`** (HOME entry `com.xtc.i3launcher.module.home.view.activity.HomeActivity`); see [`docs/SYS_CODE_QUALITY.md`](docs/SYS_CODE_QUALITY.md).

### Layout

```text
.
├── README.md
├── docs/
│   ├── INDEX.md                  # index of 36 system apps (package/version/java count/permissions/components)
│   └── SYS_CODE_QUALITY.md       # code-quality analysis of XTC system apps
├── indexes/
│   ├── system_apps.tsv           # per-app archive manifest (java count, parts, bytes)
│   └── code_maps/<App>.md        # entry/components/packages/notable classes per app
├── sources/
│   └── sys/<App>.tar.zst         # one zstd tar per app; >20 MiB split into .part-00, .part-01 ...
└── SHA256SUMS
```

### Why `.tar.zst` instead of raw `.java` files?

The 36 system apps expand to ~200k tiny files and over a dozen GB; GitHub cannot host them practically as loose files. Each archive extracts back to `<App>/sources/<package path>/*.java` plus `CODE_MAP.md`.

```bash
mkdir -p extracted
tar --zstd -xf sources/sys/AppQualitySupervisor.tar.zst -C extracted
cat sources/sys/XTCLauncher.tar.zst.part-* | zstd -d | tar -xf - -C extracted
ls extracted/XTCLauncher/sources/com/xtc/i3launcher/
```

See `indexes/system_apps.tsv` for which apps are split, part counts, and Java counts. `indexes/code_maps/*.md` and `docs/INDEX.md` are directly readable on GitHub.

### Caveats

- System apps have no `classes.dex`; code comes from quickened dex inside `vdex`. After carve + checksum repair, jadx may emit `Code decompiled incorrectly` comments for some methods, but classes, signatures and strings are essentially complete and files remain plaintext Java.
- Twelve XTC apps also present under `apps/` in the main repo (newer versions) are represented here by their system-partition versions under `sys/`.
- The `源码` column in `docs/INDEX.md` uses logical paths (`sys/<App>/sources`), corresponding to `sources/sys/<App>.tar.zst` in this repo.
- Raw APK/partition images are not included here; see companion raw dump repo <https://github.com/ASHM2011/xtc-z9-dump-raw> (private).

### Legal notice

For personal device research, interoperability, and security analysis only. Original applications, trademarks, and code belong to XTC and their respective owners. Do not use for infringement, unauthorized redistribution, or commercial purposes; comply with local laws.
