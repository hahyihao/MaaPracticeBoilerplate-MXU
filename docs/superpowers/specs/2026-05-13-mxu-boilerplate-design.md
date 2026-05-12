# MaaPracticeBoilerplate · MXU Edition · 设计文档

- 起草：2026-05-13
- 状态：草稿，待用户审

## 1. 目标

Fork [MaaXYZ/MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate)，
**把 CI 默认捆绑的 GUI 客户端从 MFAAvalonia 替换为 MXU**，其余结构尽量保持。
让 MAA 生态的脚本开发者 fork 该模板后，在不动 GUI 代码、仅写 `interface.json` + `resource/`
（可选写 `agent/` Python 自定义识别器）的情况下，
通过 push tag 触发的 CI 自动产出"MXU + MaaFramework 运行库 + 项目资源"打包成的玩家可双击运行包。

## 2. 用户与场景

- **直接用户**：MAA 生态的脚本/pipeline 开发者。
- **间接用户**：拿到产物的游戏玩家（解压双击 `mxu.exe` 即可玩自动化）。
- **典型流程**：
  1. 开发者 fork 本模板 → 改名 `MaaXXX`
  2. 在 `assets/interface.json` 写任务定义、`assets/resource/` 写 pipeline JSON、`assets/resource/image/` 放截图模板
  3. （可选）在 `agent/` 写 Python 自定义识别器/动作
  4. `git push --tags vX.Y.Z` 触发 `.github/workflows/install.yml`
  5. CI 产物 = 多平台 zip（Win / Linux / macOS × x86_64 / aarch64）
  6. 玩家下载对应平台 zip → 解压 → 双击 `mxu.exe`（或 `./mxu`）

## 3. 范围

### 3.1 改动文件（必须）

- `.github/workflows/install.yml`：替换 GUI 下载/解压/装配逻辑；**移除 `matrix.os: android`**
  （MXU 是 Tauri 桌面，无 Android GUI；本模板既然定位"为玩家做的 GUI 模板"，无 GUI 的 Android 矩阵项无产出价值）
- `README.md`：标记本模板为 MXU 版，给出与上游 boilerplate 的关系说明、引导到 MXU 文档
- `docs/zh_cn/develop/how_to_develop.md`：补充 MXU 特有的运行约定（`maafw/` 目录命名、PI V2 协议要求 ≥2.5.0 等）

### 3.2 可能改动文件（待确认）

- `tools/install.py`：当前未读，需在实施前 grep 其对 `MFA/` 目录/MFAAvalonia 命名的硬编码依赖；若有，要相应改成 MXU 结构
- `tools/requirements.txt`：若 install.py 改动引入新依赖才需要
- `.github/workflows/mirrorchyan_release.yml`：若打包文件名格式约束变化（默认应不变）

### 3.3 不动的文件（明确范围外）

- `assets/interface.json` / `assets/resource/` / `assets/MaaCommonAssets/` —— 这是开发者去填的，模板留空骨架
- `agent/main.py` / `agent/my_*.py` —— Python agent 骨架与 GUI 选择无关
- `.github/workflows/check.yml` / `sync_schema_files.yml` —— 与 GUI 无关
- `deps/` —— MaaFramework 运行库下载位置，与 GUI 无关
- `docs/zh_cn/develop/custom_configure.md` / `faq.md` —— 内容与 GUI 无关
- `package.json` / `pnpm-lock.yaml` / `maatools.config.mts` —— 文档站构建链，与 GUI 无关

## 4. 设计：`install.yml` 改造方案

### 4.1 当前（MFAAvalonia 版）核心步骤

```yaml
env:
  MFAA_VERSION: ""    # MFAAvalonia 版本

steps:
  - Download MFAAvalonia (robinraju/release-downloader, SweetSmellFox/MFAAvalonia)
    out-file-path: MFA, extract: true
    fileName 匹配： MFAAvalonia-*-{win|osx|linux}-{x64|arm64}*
  - Clean up MFAAvalonia archive   # 删 zip 原文件
  - Remove built-in runtime in MFA # 删 MFA/runtimes（因 MFAAvalonia 自带 .NET runtime）
  - Install: rsync MFA/ → install/, 然后 python tools/install.py
```

### 4.2 改造后（MXU 版）核心步骤

```yaml
env:
  MXU_VERSION: ""     # MXU 版本，留空走 latest

steps:
  - Download MXU (robinraju/release-downloader, MistEO/MXU)
    out-file-path: MXU, extract: true
    fileName 匹配： MXU-{win|macos|linux}-{x86_64|aarch64}-*.{zip|tar.gz}
  - Clean up MXU archive            # 删压缩包原文件
  # 注意：MXU 不需要 "Remove built-in runtime" —— Tauri 编译产物不含运行时
  - Install:
      - 把 MXU/mxu.exe（或 mxu）放到 install/ 根
      - 由 tools/install.py 处理 MaaFramework bin → install/maafw/ 的转移
      - 由 tools/install.py 装配 interface.json / resource/ / agent/ / LICENSE 到 install/
```

### 4.3 命名映射的具体变化

| 字段 | 当前（MFAAvalonia） | 改造后（MXU） |
|---|---|---|
| GUI 仓库 | `SweetSmellFox/MFAAvalonia` | `MistEO/MXU` |
| `os` 匹配 | `win` / `osx` / `linux` | `win` / `macos` / `linux` |
| `arch` 匹配 | `x64` / `arm64` | `x86_64` / `aarch64` |
| 压缩格式 | `.zip` 全部 | win/win-aarch64 为 `.zip`；linux/macos 为 `.tar.gz` |
| 工件下载目录 | `MFA/` | `MXU/` |
| 环境变量名 | `MFAA_VERSION` | `MXU_VERSION` |
| "Remove built-in runtime" 步骤 | 删 `MFA/runtimes` | **删除整个步骤**（MXU 不含 runtime） |

### 4.4 与 `tools/install.py` 的协同约定

`install.py` 当前实现尚未通读 —— 实施阶段第 1 步是 grep `MFA|MFAAvalonia|runtimes`，看是否有 GUI 相关硬编码。

**决议（实施阶段执行）**：
- 若 `install.py` 对 GUI **无**硬编码 → `install.yml` 直接把 MXU 解压结果搬到 `install/`，`install.py` 不动
- 若 `install.py` **有**硬编码 → 改 `install.py` 适配 MXU 命名/结构；不在 `install.yml` 里堆 shell 把 MXU "伪装"成 MFAAvalonia 形状

判定原则：让 `install.py` 反映真实底座，避免 yml 里掩盖语义。

## 5. 产物形态

CI 跑完一份 release，每个平台产出一个 zip：

```text
MaaXXX-{os}-{arch}-vX.Y.Z.zip
├── mxu.exe (或 mxu)              # MXU GUI
├── maafw/                         # MaaFramework 运行库
│   ├── MaaFramework.dll
│   ├── MaaToolkit.dll
│   └── ... （来自 MaaFramework release 的 bin/ 内容）
├── interface.json                 # 来自项目 assets/
├── resource/                      # 来自项目 assets/
│   ├── pipeline/
│   ├── image/
│   └── ...
├── agent/                         # （若项目用了）
│   ├── main.py
│   └── my_*.py
└── LICENSE
```

玩家拿到后 → 双击 `mxu.exe` 即可。

## 6. 验收标准

- [ ] CI workflow 在 fork 仓库 push tag 时跑通，所有 8 个 matrix 项（4 os × 2 arch，android 排除 GUI）成功
- [ ] Windows x86_64 产物本地双击 `mxu.exe`，能进入主界面、加载 `interface.json`、列出任务
- [ ] 产物结构与 §5 一致
- [ ] 替换前后 `git diff` 局限于 §3.1/§3.2 列出的文件
- [ ] README 标注：模板基于 [MaaXYZ/MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) fork，
  GUI 替换为 [MistEO/MXU](https://github.com/MistEO/MXU)；
  附 AGPL-3.0（MXU 自带）合规说明

## 7. 风险与未决事项

### 7.1 已知风险

- **MXU 不支持 android**：已决议（§3.1）在 matrix 中移除 `android`。不再讨论。
- **tar.gz 解压**：`robinraju/release-downloader@v1` 的 `extract: true` 对 tar.gz 的支持需验证；
  若不支持，改用 `tar -xzf` shell 解压。
- **MXU 命令行参数与 `tools/install.py`**：install.py 可能假设 GUI 有特定 CLI（如生成快捷方式或自启动注册），
  MXU 的 `--autostart` / `-i` / `-q` 参数与 MFAAvalonia 是否兼容需验证。
- **PI V2 协议版本**：MXU 要求 PI v2.5.0+；boilerplate 自带的 sample interface.json 协议版本若低于 2.5.0，
  开发者初次跑会报错。需在 README/docs 显式说明。

### 7.2 待回答问题

- 项目最终名字（仓库名、二进制名、release 名前缀）？默认沿用 boilerplate 命名 `MaaXXX`，
  或改为更具识别度的（如 `MaaPracticeBoilerplate-MXU`）？
- 是否启用 Mirror酱 发布通道？默认 `if: false` 关闭，需要时打开。
- Linux 构建是否值得保留？MXU 提供 Linux 包，但 MAA 生态主流玩家在 Windows，
  Linux/macOS 维护成本（测试不到）vs 完整性。倾向于**保留全平台 matrix**，反正官方 release-downloader 已现成。

## 8. 不做的事

- 不改 MXU 本身的源码（MXU 走官方 release）
- 不写具体游戏的 pipeline / interface.json —— 这是模板，应保持空白骨架
- 不引入额外构建工具链（Node/Rust/Tauri SDK 都不需要，CI 只下载 release artifact）
- 不并行支持 MFAAvalonia + MXU 双 GUI 选项（保持单一选择，简化模板；想要 MFAAvalonia 的用户用上游模板）
- 不接管 MXU 的 issue / 用户支持 —— 跨域问题（GUI 本身 bug）引导到 MistEO/MXU 仓库
