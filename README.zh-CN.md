<div align="center">
  <img src="assets/AppIcon.png" alt="Toki App Icon" width="112" height="112" />
  <h1>Toki</h1>
  <p><strong>AI 用了多少，抬眼就知道。</strong></p>
  <p>仅 ~2.8 MB、100% 纯原生 Swift 打造的 macOS 菜单栏本地 AI Token 与费用仪表盘。</p>
  <p>
    <a href="https://github.com/wwzhuang01/toki/releases/latest"><strong>下载 macOS 版 (.dmg)</strong></a> ·
    <a href="https://wwzhuang01.github.io/toki/?lang=zh"><strong>在线交互预览</strong></a> ·
    <a href="README.md"><strong>English</strong></a>
  </p>
  <p>
    <a href="#核心亮点">核心亮点</a> ·
    <a href="#支持的工具">支持的工具</a> ·
    <a href="#安装方式">安装方式</a> ·
    <a href="#隐私与本地运行">隐私保障</a> ·
    <a href="#cli-与独立配置">CLI 与配置</a> ·
    <a href="#常见问题">常见问题</a>
  </p>
  <p>
    <a href="https://github.com/wwzhuang01/toki/releases/latest">
      <img src="https://img.shields.io/github/v/release/wwzhuang01/toki?style=flat-square&label=Release&color=595ccc" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/macOS-14%2B-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+" />
    <img src="https://img.shields.io/badge/架构-Universal%20(arm64%20%2B%20x86__64)-2dd4bf?style=flat-square" alt="Universal Binary" />
    <img src="https://img.shields.io/badge/Swift-6-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift 6" />
    <img src="https://img.shields.io/badge/License-MIT-34d399?style=flat-square" alt="MIT License" />
  </p>
</div>

---

**Toki**（取 *Token* 与日语「時 / Toki · 此刻」双关）常驻在 macOS 顶部菜单栏，自动汇总本机 AI 编程工具的 Token 消耗与预估费用——**免登录、不填 API Key、零 Electron / Node 负担**。

<div align="center">
  <img src="docs/preview-zh.png" alt="Toki macOS 菜单栏弹窗预览" width="440" />
  <br />
  <sub>想先点点看？前往<a href="https://wwzhuang01.github.io/toki/?lang=zh">项目主页</a>体验可交互弹窗预览。</sub>
</div>

## 核心亮点

- **菜单栏抬眼可见**：极简单色矢量图标（自动适配浅色/深色菜单栏）搭配整数化今日用量（如 `329M`），支持在设置中切换「精简 / 带前缀 / 带费用」三种显示格式。
- **三维度交互趋势图**：支持 **今日 / 7 天 / 30 天** 切换，原生 **Swift Charts** 堆叠柱状图可在 **Token / 费用 / 请求数** 之间自由切换，悬停任意柱条即看各工具明细。
- **费用估算与缓存节省**：展示四维 Token 拆分（未缓存输入、缓存读取、缓存写入、输出/推理），自动拉取并缓存公开 LiteLLM 价格表（24h 刷新），支持 **USD / CNY** 切换、自定义汇率与单模型价格覆盖。
- **细粒度控制与一键导出**：设置面板可按工具单独启停、实时查看检测状态与扫描路径、自定义兜底刷新间隔（`15s–300s`），弹窗底部支持一键「复制摘要」。
- **纯原生、仅 ~2.8 MB**：100% Swift 6 + SwiftUI + AppKit 双架构通用包（Apple Silicon + Intel），内置增量扫描缓存 + `FSEvents` 目录监听，跨午夜自动归零、睡眠唤醒即时刷新，点击外部或按 `Esc` 收起，支持开机自启与中英双语界面。

## 支持的工具

**无需登录账号，无需填写 API Key**，Toki 直接只读扫描本机默认目录：

| 工具 | 默认本地路径 | 环境变量覆盖 |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/projects` | `CLAUDE_CONFIG_DIR` |
| **Codex** | `~/.codex/sessions` | `CODEX_HOME` |
| **Antigravity** | `~/.gemini/antigravity*`、`~/.config/antigravity` | `ANTIGRAVITY_DATA_DIR`（支持逗号分隔） |
| **OpenCode** | `~/.local/share/opencode` | `OPENCODE_DATA_DIR`、`XDG_DATA_HOME` |

<details>
<summary><strong>统计口径与解析细节（如何保证本地计数准确）</strong></summary>

- **Claude Code**：按 `messageId:requestId` 流式去重，计入 `advisor_message` 与 1h 缓存写入，同时支持 `.jsonl` 与 zstd 压缩的 `.jsonl.zst` 日志。
- **Codex**：完整处理累计快照差分、基线重置、中断间隙补齐、Fork 过滤与跨文件去重。
- **Antigravity**：使用原生 SQLite3 + 纯 Swift Protobuf 解码器直接解析会话，支持模型名动态学习。
- **OpenCode**：基于 `rowid` 的 SQLite3 增量扫描，兼容 v1/v2 表结构及 JSON 历史记录回退。

</details>

## 安装方式

1. 前往 [GitHub Releases](https://github.com/wwzhuang01/toki/releases/latest) 下载最新的通用安装包 `Toki-*-universal.dmg`（约 2.8 MB，支持 Apple Silicon 与 Intel Mac；可选用 `shasum -a 256 -c Toki-*-universal.dmg.sha256` 校验完整性）。
2. 双击打开 `.dmg`，将 **Toki.app** 拖入 `Applications`（应用程序）目录。
3. 从启动台或 Spotlight 启动 **Toki** 即可——正式发布版已使用 Apple Developer ID 签名并通过 Apple 公证（Notarized），macOS Gatekeeper 开箱放行。

> [!NOTE]
> 仅限旧版 `v1.0.0` / `v1.0.1` 或自行 ad-hoc 编译的包：未公证构建首次打开若提示「无法验证开发者」，可在终端执行一次：
> `xattr -dr com.apple.quarantine /Applications/Toki.app`

## 隐私与本地运行

- **只读访问**：绝不写入或修改任何 AI 工具的数据目录、数据库与会话记录。
- **零遥测、零上传**：你的提示词、代码与对话内容完全留在本地 Mac。
- **唯一可选网络请求**：每 24 小时拉取一次公开的 [LiteLLM 价格表](https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json) 用于估算费用（离线时自动使用本地缓存）。
- **独立缓存目录**：所有增量扫描缓存与费率缓存仅保存在 `~/Library/Caches/io.github.wwzhuang01.toki/`。

## CLI 与独立配置

### CLI 导出 JSON

想把用量接入 **SketchyBar**、**Raycast** 或自己的 Shell 脚本？安装后即可直接调用内置二进制将结构化 JSON 输出到标准输出（`--days` 支持 `1`、`7`、`30`）：

```sh
/Applications/Toki.app/Contents/MacOS/Toki --dump-json --days 7
```

如需指定自定义主目录进行测试或排查，可设置 `TOKI_DATA_HOME=/path/to/home`。

### 独立配置

Toki 默认零配置开箱即用。如需自定义数据源路径、模型别名、过滤规则或覆盖单价，可创建 `~/.config/toki/config.json`（也支持通过 `TOKI_CONFIG_PATH` 或 `XDG_CONFIG_HOME` 指定）。

如果本机存在 `~/.t3/userdata/settings.json`（或通过 `T3CODE_HOME` 指定），Toki 会自动只读兼容其中的 `providerInstances`、`usageModelAliases`、`usageModelFilter` 和 `usagePriceOverrides`；同名配置项以 `~/.config/toki/config.json` 优先。

<details>
<summary><strong>查看 <code>~/.config/toki/config.json</code> 完整示例</strong></summary>

```json
{
  "modelAliases": {
    "my-proxy/claude-sonnet": "claude-sonnet-4-6"
  },
  "modelFilter": {
    "exclude": [
      { "model": "test-model" }
    ]
  },
  "priceOverrides": {
    "my-custom-model": {
      "inputCostPerMillionTokens": 3.0,
      "outputCostPerMillionTokens": 15.0,
      "cacheReadCostPerMillionTokens": 0.3,
      "cacheWriteCostPerMillionTokens": 3.75
    }
  },
  "sources": {
    "claude": ["~/work/.claude"],
    "codex": ["~/work/.codex"],
    "antigravity": ["~/work/antigravity"],
    "opencode": ["~/work/opencode"]
  }
}
```

</details>

## 从源码构建

需要 **macOS 14+** 与 **Swift 6**（Xcode 16+）。

```sh
# 运行单元测试
swift test

# 编译 Release 版本
swift build -c release

# 从本地构建的 CLI 输出 JSON
.build/release/Toki --dump-json --days 7

# 打包 Apple Silicon + Intel 通用 .app 与 .dmg
./scripts/package-app.sh
./scripts/package-dmg.sh
```

<details>
<summary><strong>构建、签名与公证环境变量</strong></summary>

- `TOKI_ARCHS="arm64"`：本地开发仅编单架构以加快构建速度（默认 `"arm64 x86_64"`）。
- `TOKI_BUNDLE_ID="io.github.yourname.toki"`：自定义 Bundle Identifier。
- `TOKI_VERSION="1.0.2"` / `TOKI_BUILD_NUMBER="3"`：覆盖 `CFBundleShortVersionString` 与 `CFBundleVersion`。
- `TOKI_CODESIGN_IDENTITY="Developer ID Application: ..."`（或 `APPLE_SIGNING_IDENTITY`）：使用 Developer ID 正式签名并启用 Hardened Runtime 与时间戳（默认 `-` 自签名）。
- `TOKI_NOTARIZE=1`：对 `Toki.app` 与 `Toki.dmg` 执行 Apple 公证、装订票据并用 `spctl` 验签（需配置 `APPLE_API_ISSUER`、`APPLE_API_KEY`、`APPLE_API_KEY_PATH`）。
- `TOKI_ZSTD_ARCHIVE=/path/to/zstd-1.5.7.tar.gz`：离线打包时指定本地校验通过的 zstd 源码包。
- `TOKI_DATA_HOME=/path/to/home`：命令行 `--dump-json` 指定自定义主目录。

</details>

## 常见问题

- **为什么预估费用和我的订阅账单不完全一致？**
  Toki 基于公开的 LiteLLM 模型单价表计算等价 API 费用。订阅制套餐（如 Claude Max、ChatGPT Plus/Pro）本身不对外提供账单接口，因此该数值反映的是「按标准 API 计费的等价花费」。如使用中转代理或自定义费率，可通过 `config.json` 中的 `modelAliases` / `priceOverrides` 校准。
- **某个工具装了但没看到数据怎么办？**
  打开 **设置 → 数据来源** 即可查看各工具当前的检测状态（可用 / 未检测到 / 部分可用 / 已停用）与实际扫描路径。若数据存放在非默认目录，可通过对应环境变量或 `config.json` 的 `sources` 字段补充路径。
- **常驻菜单栏会占内存或耗电吗？**
  不会。Toki 是纯原生 Swift / AppKit 应用，基于 `FSEvents` 目录事件驱动和字节偏移 / `rowid` 增量缓存，空闲时 CPU 与内存占用几乎为零。

## 致谢

- [T3 Code](https://github.com/pingdotgg/t3code)：感谢其在多服务商本地用量统计口径与配置兼容性上的参考与启发。
- [Magpie](https://github.com/yetone/magpie)：感谢其在趋势图交互（`Token / 费用 / 请求` 切换与柱状图悬停浮层明细卡片）上的设计灵感。
- [LiteLLM](https://github.com/BerriAI/litellm)：提供公开的模型价格表（`model_prices_and_context_window.json`），用于费用与缓存节省估算。
- [zstd](https://github.com/facebook/zstd)：提供 `.jsonl.zst` 归档解压能力（BSD-3-Clause 协议，完整协议文件随应用包一同分发）。

## 免责声明

Toki 是独立的开源项目，与 Anthropic、OpenAI、Google、OpenCode 等官方无隶属、背书或赞助关系。文中提及的所有产品名称与商标均归各自所有者所有。

## 开源协议

[MIT](LICENSE)
