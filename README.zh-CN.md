<div align="center">

<img src="Assets/AppIcon/FanControlLogo.png" width="112" height="112" alt="Fan Control 应用图标" />

# Fan Control

**面向 Apple Silicon Mac 的开源、原生智能风扇控制工具**<br/>
基于 **Rust 与 GPUI** 构建，支持 **macOS 原生 Liquid Glass 液态玻璃**、预测型智能温控、自定义曲线与桌面小组件。

[![最新版本](https://img.shields.io/github/v/release/sm-yjr/fan-control?style=flat-square&logo=github&label=Release&color=2563EB)](https://github.com/sm-yjr/fan-control/releases/latest)
[![下载量](https://img.shields.io/github/downloads/sm-yjr/fan-control/total?style=flat-square&color=6366F1&label=Downloads)](https://github.com/sm-yjr/fan-control/releases)
[![CI](https://github.com/sm-yjr/fan-control/actions/workflows/ci.yml/badge.svg)](https://github.com/sm-yjr/fan-control/actions/workflows/ci.yml)
[![支持平台](https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-0F172A?style=flat-square&logo=apple)](https://github.com/sm-yjr/fan-control/releases/latest)
[![Rust](https://img.shields.io/badge/Rust-1.98%2B%20%26%20GPUI-EA580C?style=flat-square&logo=rust)](Cargo.toml)
[![许可证: GPL v3](https://img.shields.io/badge/License-GPLv3-10B981?style=flat-square)](LICENSE)

<p>
  <a href="https://github.com/sm-yjr/fan-control/releases/latest"><strong>⬇ 下载签名公证版 DMG</strong></a>
  &nbsp;·&nbsp;
  <a href="README.md"><strong>English</strong></a>
  &nbsp;·&nbsp;
  <a href="#核心特性">核心特性</a>
  &nbsp;·&nbsp;
  <a href="#同类对比">同类对比</a>
  &nbsp;·&nbsp;
  <a href="#安全架构与睡眠恢复">安全架构</a>
  &nbsp;·&nbsp;
  <a href="#从源码构建">源码构建</a>
</p>

<br/>

<img src="docs/images/social-preview.png" alt="Fan Control — 基于 Rust 与 GPUI 打造的 Apple Silicon 原生 Liquid Glass 风扇控制工具" width="100%" />

</div>

---

> [!WARNING]
> **硬件安全提示**：风扇控制会直接修改硬件状态。激进或配置不当的曲线可能导致过热、降频、数据丢失或硬件损坏。首次使用请保持**系统自动**模式，并在自定义模式中保留温度余量。本软件按 [GPL-3.0-only](LICENSE) 无担保条款提供。

## 核心特性

macOS 上常见的风扇工具往往将温控曲线与智能模式锁在付费订阅之后，或沿用面向 Intel 时代的瞬时阈值策略。**Fan Control** 使用 Rust 为现代 **Apple Silicon（M1–M5）** 从底层重写，完全开源免费、代码可审计，并围绕硬件容错设计。

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🦀 Rust + GPUI + 原生 Liquid Glass</h3>
      主窗口、菜单栏浮窗与曲线编辑器采用 <strong>GPUI</strong> Metal GPU 加速渲染，在 macOS 26+ 上挂载原生 <code>NSGlassEffectView</code> 液态玻璃材质（macOS 14–15 自动降级为 <code>NSVisualEffectView</code>）。事件驱动唤醒与隐藏窗口零无效重绘，后台常驻极低开销。
    </td>
    <td width="50%" valign="top">
      <h3>🌡️ 预测型智能散热</h3>
      避免跟随 1 秒瞬时核心尖峰频繁启停：综合 30 秒芯片滤波、90 秒机身热浸模型、热点独立下界（<code>TCMb</code> / <code>TCMz</code>）、20 秒升温趋势前瞻，以及 21 档<strong>散热偏好</strong>微调滑杆。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ 有界租约硬件安全架构</h3>
      独立签名的 root helper（协议 v9）强制执行硬件 RPM 上下限、console-user 对端校验与<strong>有界控制租约</strong>。GUI 崩溃、卡死、失联或系统睡眠时，风扇自动安全交还 macOS 固件接管。
    </td>
    <td width="50%" valign="top">
      <h3>🍎 Apple Silicon M1–M5 原生适配</h3>
      内置 <strong>M1、M2、M3、M4、M5</strong>（含 Pro / Max / Ultra）分代 SMC 温度节点映射。支持多风扇 MacBook Pro、Mac Studio 与 Mac mini；无风扇 MacBook Air 自动进入只读温度监测模式。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📈 交互式曲线与桌面小组件</h3>
      支持迟滞调节与停转语义的可拖拽温控曲线画布、Metal 绘制的 180° 转速表盘、10 分钟真实时间戳温度趋势图、可搜索的 SMC 传感器列表，以及原生只读 <strong>WidgetKit</strong> 桌面小组件。
    </td>
    <td width="50%" valign="top">
      <h3>✨ 公证分发、双语与无障碍</h3>
      Developer ID 由内到外签名并通过 Apple 公证的 DMG，支持 Ed25519 验签的 <strong>Sparkle</strong> 自动更新、完整中英文界面、深浅色外观、Reduce Motion、键盘导航与 AccessKit / VoiceOver。
    </td>
  </tr>
</table>

---

## 同类对比

| 特性 | Fan Control | Macs Fan Control（免费版） | Macs Fan Control Pro / TG Pro | macOS 系统默认 |
| :--- | :---: | :---: | :---: | :---: |
| **完全免费与开源（GPLv3）** | ✅ | ❌ 闭源 | ❌ 付费 | ❌ 闭源 |
| **Apple Silicon M1–M5 分代 SMC 映射** | ✅ | ⚠️ 基础 | ✅ | ✅ 固件 |
| **预测型智能散热 + 21 档散热偏好** | ✅ | ❌ | ⚠️ 阈值驱动 | ⚠️ 偏保守延迟起转 |
| **交互式温控曲线与迟滞** | ✅ | ⚠️ 仅单传感器 | ✅ | ❌ |
| **Rust + GPUI + 原生 Liquid Glass** | ✅ | ❌ | ❌ | — |
| **原生 WidgetKit 桌面小组件** | ✅ | ❌ | ⚠️ 付费 / 受限 | ❌ |
| **可审计有界租约 Helper 与睡眠交还** | ✅ | ❌ 闭源守护进程 | ❌ 闭源守护进程 | ✅ 固件 |
| **Apple 公证 DMG + Sparkle 自动更新** | ✅ | ✅ | ✅ | ✅ |

---

## 安装与权限

1. 前往 **[GitHub Releases](https://github.com/sm-yjr/fan-control/releases/latest)** 下载最新版本的签名公证 DMG。
2. 打开 DMG，将 **`FanControl.app`** 拖入 **`应用程序（Applications）`**。
3. 启动 **Fan Control**，应用会常驻顶部菜单栏。

**只读监控零权限门槛**：查看温度传感器、趋势图以及保持**系统自动**模式都不需要安装 root helper。仅在你启用主动控速（智能散热、固定转速或自定义曲线）时，才会按需发起管理员授权安装。

- **Helper 位置**：`/Library/PrivilegedHelperTools/com.local.fan-control.helper` 与 `/Library/LaunchDaemons/com.local.fan-control.helper.plist`
- **运行时 Socket**：`/Library/PrivilegedHelperTools/com.local.fan-control.runtime/helper.sock`（root 持有，无额外写权限）
- **用户配置路径**：`~/.config/fan-control/config.json`（兼容早期 Swift 配置、自定义曲线与 UUID）
- **稳定更新源（Sparkle 2.9.2，Ed25519 验签）**：`https://github.com/sm-yjr/fan-control/releases/latest/download/appcast.xml`

---

## 安全架构与睡眠恢复

Fan Control 采用**单可执行文件双角色设计**：正常启动为菜单栏 GUI，以 `--helper` 启动时作为独立签名的 root daemon 运行。helper 禁止链接 `Sparkle.framework` 或任何仅存在于 `.app` 内的动态框架（CI 使用 `otool -L` 自动核验）。

```mermaid
flowchart LR
    GUI["FanControl GUI<br/>(Rust · GPUI · Liquid Glass)"]
    SOCK["Root 持有 Unix Socket<br/>(协议 v9 · 有界控制租约)"]
    HELPER["独立签名 Root Helper<br/>(Peer 校验 · 硬件限幅)"]
    SMC["Apple Silicon SMC<br/>(IOKit · 实测转速与模式)"]
    AUTO["macOS 系统自动<br/>(固件接管)"]

    GUI -- "心跳与目标请求" --> SOCK
    SOCK --> HELPER
    HELPER -- "读取真实模式并限幅写入" --> SMC
    HELPER -. "租约过期 / GUI 异常退出 /<br/>用户切换 / 睡眠前交还" .-> AUTO
```

### 核心容错机制

- **有界控制租约（协议 v9）**：GUI 失联、异常崩溃或当前 console-user 变更时，helper 会在租约到期后自动将风扇交还系统，完全不依赖 GUI 退出回调。
- **保留固件目标的交还策略**：协议 9 确认交还系统后保留固件目标寄存器，不再清零 `F*Tg` 覆盖系统决策。
- **睡眠前有界交还与唤醒多时点重查**：系统睡眠前先完成有界交还再确认电源事件；唤醒后在多个时点重查硬件并直接读取**真实 SMC 模式**，避免受限于进程内旧缓存。
- **不可绕过的紧急保护**：固定转速与自定义曲线始终受硬件 RPM 上下限、采样新鲜度检查、严重/危险热压力以及原始芯片温度 ≥ 96°C 紧急保护约束。
- **诚实的状态反馈**：用户设定目标不会伪装成当前实测 RPM，“系统自动”仅在 SMC 回读确认后才显示为已生效。

<details>
<summary><strong>深入说明：智能散热热模型与同机两点体感校准</strong></summary>

- **持续热负载过滤**：芯片温度经 30 秒滤波、机身内部热节点经 90 秒滤波，结合持续 CPU 负载与 CPU/GPU 升温趋势（4 秒确认、20 秒前瞻），通过上升 20 秒、下降 90 秒的惯性模型平滑输出。
- **独立热点保护下界**：CPU 聚合均值 `TCMb` 与芯片热点 `TCMz` 分离计算；持续热点 30 秒过滤后将 `65–95°C` 映射为 `0–80%` 散热下界，防止冷机身稀释局部持续热点。
- **平缓渐变与冷却驻留**：常规升速上限 `+100 RPM/s`、降速上限 `-35 RPM/s`；启动阈值 12%、退出阈值 5%，有效散热后保留 180 秒冷却驻留并需连续低需求至少 60 秒且接近硬件最低转速后再交还系统。
- **21 档散热偏好**：默认 `0` 保持原策略；更凉快每档绝对增加 2 个需求百分点（`+10` 增加 20 个百分点，上限 100%）；更安静日常最多降低 8 个百分点，并在芯片最高温 `80–90°C` 区间平滑撤销减速。
- **体感目标（默认 38°C，可调 30–45°C）**：仅在同设备使用外部温度计完成两个稳定状态实测（内部参考传感器温差至少 `3°C`）后启用。界面明确标注为**表面估计**，不将内部传感器读数宣称为键盘表面实测；高于校准范围时停止估计并保留高端保守散热下界。
- **实测证据边界**：自动化测试确认策略会在持续负载阶段提前介入，持续性能与机壳表面温度相对系统默认的实测改善仍需同机同负载对比。完整说明见 [Rust 产品验收清单](docs/rust-product-acceptance.md) 与 [传感器语义说明](docs/sensor-semantics.md)。

</details>

---

## Apple Silicon 机型适配与验收范围

本项目面向 **Apple Silicon Mac 与 macOS 14+（仅 arm64）**，不包含 Intel Mac 支持。

| Mac 家族 | 运行行为 |
| :--- | :--- |
| **MacBook Pro** | 按实际风扇数量与硬件 RPM 范围独立控制，保留睡眠前交还与唤醒恢复 |
| **Mac Studio** | 按实际风扇数量分别控制，包含 Max 与 Ultra 芯片代际映射 |
| **Mac mini** | 按检测到的风扇数量与硬件 RPM 上下限控制 |
| **MacBook Air** | 无内置风扇时仅提供只读温度监测，自动禁用风扇控制 |

> **如实验收边界**：上表对应代码层的芯片代际适配范围（`M1`–`M5`，含 Pro / Max / Ultra）。CI 与单元测试通过仅证明代码和打包校验通过，不代表每种芯片、机型与 macOS 组合均已完成实机验收。详细验收状态见 **[Rust 产品验收清单](docs/rust-product-acceptance.md)**，也欢迎通过 **[Apple Silicon 实机测试报告](https://github.com/sm-yjr/fan-control/issues/new?template=hardware_report.yml)** 反馈你的机型实测结果。

### 桌面小组件（WidgetKit）

内置原生小号与中号桌面小组件，展示 CPU 温度、实测 RPM 与最近 10 分钟趋势曲线，点按可直接打开主应用。小组件只读主应用写入的 App Group 快照，无法控制风扇或访问 root helper。验收状态见 [Widget 验收清单](docs/widget-acceptance.md)。

---

## 从源码构建

仅需 **Apple Silicon Mac**、**macOS 14+**、**Command Line Tools** 与 **Rust 1.98+**，无需安装完整 Xcode：

```bash
xcode-select --install
rustup component add rustfmt clippy

# 构建 Cargo workspace（arm64，MACOSX_DEPLOYMENT_TARGET=14.0）
MACOSX_DEPLOYMENT_TARGET=14.0 cargo build --locked

# 执行格式、Clippy（零警告）与全部工作区单元测试
./script/test_rust.sh

# 验证桌面小组件共享数据协议
./script/test_widget.sh

# 打包本地 FanControl.app 并验证 Sparkle 运行时加载
./script/package_app.sh
./script/test_update_runtime.sh
```

在不接触硬件、不修改 `~/.config/fan-control/config.json` 的隔离演示模式下预览界面：

```bash
./dist/FanControl.app/Contents/MacOS/FanControl --demo
```

### 工作区架构与迁移状态

生产技术栈已全面迁移至 Rust，工作区包含四个 crate：

| Crate | 职责 |
| :--- | :--- |
| `fan-core` | 硬件无关的热模型、曲线、安全策略与配置兼容性 |
| `fan-platform` | Rust IOKit/SMC 访问、Unix socket（协议 v9）、root helper 与控制租约 |
| `fan-app` | GPUI + GPUI Kit 界面、原生 Liquid Glass、`NSStatusItem` 桥接、Sparkle 动态加载与小组件快照 |
| `fan-licenses` | 依赖 SPDX 许可证审计与随包声明生成 |

`Sources/` 中的旧 Swift 源码暂时保留作为行为与配置迁移对照，不参与新应用构建。

<details>
<summary><strong>本地运行命令与正式预构建发布流程</strong></summary>

#### 本地启动与诊断入口

```bash
./script/build_and_run.sh            # 构建并启动 GUI（仅精准终止当前路径 GUI，不误杀 root helper）
./script/build_and_run.sh --verify   # 启动并检查 GUI 进程存在性
./script/build_and_run.sh --logs     # 查看应用与 helper 日志
./script/build_and_run.sh --telemetry
./script/build_and_run.sh --debug
```

#### 本地 Release 打包与 DMG 包装检查

```bash
APP_VERSION=0.7.3 \
BUILD_NUMBER=703 \
BUILD_CONFIGURATION=release \
ARCHITECTURES=arm64 \
./script/package_app.sh

./script/package_dmg.sh \
  dist/FanControl.app \
  dist/FanControl-local-check.dmg \
  "Fan Control 本地检查"
hdiutil verify dist/FanControl-local-check.dmg
```

#### 正式预构建发布流程

正式发布采用“本地编译并上传候选包，Actions 只做校验、公证、生成更新签名和发布”的预构建路线：本地在 arm64 上使用 Developer ID 按由内到外顺序（Installer → Downloader → Autoupdate → Updater → Framework → Helper → App，`script/sign_app.sh`）签名打包后，压缩为 `FanControl-VERSION-prebuilt.zip` 上传至 `targetCommitish` 指向完整源码 SHA 的草稿 Release，再通过 `workflow_dispatch` 触发 `.github/workflows/release.yml`（输入 `release_tag`、`source_sha`、`ci_run_id`、`candidate_sha256`）。Actions 核验 CI、源码树一致性、ZIP 哈希、签名与独立 helper 隔离后，使用 GitHub Secrets 完成 App 与 DMG 公证及 Sparkle Ed25519 签名发布，不在远端重复编译。

</details>

---

## 参与贡献、安全与许可证

- **参与贡献与实机反馈**：请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 或提交 [Apple Silicon 实机测试报告](https://github.com/sm-yjr/fan-control/issues/new?template=hardware_report.yml)。
- **安全漏洞披露**：涉及 root helper、socket 或更新器安全问题，请按 [SECURITY.md](SECURITY.md) 私下报告。
- **开源许可证**：采用 **[GNU General Public License v3.0 only](LICENSE)**。Sparkle 与 Rust 依赖许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

<div align="center">
  <br/>
  <sub>如果 Fan Control 让你的 Apple Silicon Mac 更冷静、更可控，欢迎点一颗 ⭐ 支持项目！</sub>
</div>
