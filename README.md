<div align="center">
  <img src="assets/AppIcon.png" alt="Toki App Icon" width="112" height="112" />
  <h1>Toki</h1>
  <p><strong>Your AI tokens, one glance away.</strong></p>
  <p>A ~2.8 MB, pure native Swift macOS menu bar dashboard for local AI coding token usage and spend.</p>
  <p>
    <a href="https://github.com/wwzhuang01/toki/releases/latest"><strong>Download for macOS (.dmg)</strong></a> ·
    <a href="https://wwzhuang01.github.io/toki/?lang=en"><strong>Live Preview</strong></a> ·
    <a href="README.zh-CN.md"><strong>简体中文</strong></a>
  </p>
  <p>
    <a href="#features">Features</a> ·
    <a href="#supported-tools">Supported Tools</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#privacy">Privacy</a> ·
    <a href="#cli--configuration">CLI &amp; Config</a> ·
    <a href="#faq">FAQ</a>
  </p>
  <p>
    <a href="https://github.com/wwzhuang01/toki/releases/latest">
      <img src="https://img.shields.io/github/v/release/wwzhuang01/toki?style=flat-square&label=Release&color=595ccc" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/macOS-14%2B-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+" />
    <img src="https://img.shields.io/badge/Arch-Universal%20(arm64%20%2B%20x86__64)-2dd4bf?style=flat-square" alt="Universal Binary" />
    <img src="https://img.shields.io/badge/Swift-6-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift 6" />
    <img src="https://img.shields.io/badge/License-MIT-34d399?style=flat-square" alt="MIT License" />
  </p>
</div>

---

**Toki** (*Token* + Japanese *時 / Toki*, meaning *time / moment*) sits quietly in your macOS menu bar and tracks your local AI coding tokens and estimated spend automatically — **zero accounts, zero API keys, and zero Electron/Node overhead**.

<div align="center">
  <img src="docs/preview-en.png" alt="Toki macOS Menu Bar Popover Preview" width="440" />
  <br />
  <sub>Want to click around first? Try the <a href="https://wwzhuang01.github.io/toki/?lang=en">interactive popover preview</a> on the homepage.</sub>
</div>

## Features

- **Menu Bar at a Glance**: Monochrome template icon (auto-adapts to Light & Dark menu bars) paired with a live compact today readout (`329M`). Switch formats in Settings between Compact (`329M`), With Prefix (`Today 329M`), or With Cost (`329M · $129.65`).
- **Interactive Stacked Trends**: Inspect **Today / 7 Days / 30 Days** summaries and switch the **Swift Charts** trend view across **Tokens**, **Cost**, and **Requests**, complete with provider-stacked bars and hover breakdown tooltips.
- **Estimated Spend & Cache Savings**: Four-channel token breakdown (`Uncached input`, `Cache read`, `Cache write`, `Output` + `Reasoning`) plus automatic **USD / CNY** cost and prompt-cache savings estimation via the public LiteLLM rate table (cached 24h), with custom exchange rates and per-model price overrides.
- **Per-Tool Control & Quick Export**: Enable or disable individual tools, inspect live source detection status and scanned directories in Settings, tune fallback refresh intervals (`15s–300s`), and **Copy Summary** to your clipboard in one click.
- **Pure Native & ~2.8 MB**: Built in 100% Swift 6 + SwiftUI + AppKit as a Universal Binary (`arm64` + `x86_64`). Uses incremental scan caching + `FSEvents` watching, resets automatically at local midnight, refreshes on wake, dismisses on outside click or `Esc`, supports Launch at Login, and speaks **English / 简体中文**.

## Supported Tools

No logins, browser cookies, or API keys required. Toki reads local history directly from standard tool directories:

| Tool | Default Local Path | Environment Override |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/projects` | `CLAUDE_CONFIG_DIR` |
| **Codex** | `~/.codex/sessions` | `CODEX_HOME` |
| **Antigravity** | `~/.gemini/antigravity*`, `~/.config/antigravity` | `ANTIGRAVITY_DATA_DIR` *(comma-separated)* |
| **OpenCode** | `~/.local/share/opencode` | `OPENCODE_DATA_DIR`, `XDG_DATA_HOME` |

<details>
<summary><strong>How Toki keeps local accounting accurate</strong></summary>

- **Claude Code**: Deduplicates streamed message blocks by `messageId:requestId`, accounts for `advisor_message` calls and 1h cache writes, and reads both `.jsonl` and zstd-compressed `.jsonl.zst` transcripts.
- **Codex**: Handles cumulative snapshot diffs, baseline rebases, pending-gap reconciliation, fork suppression, and cross-file deduplication.
- **Antigravity**: Reads conversations directly via native SQLite3 and a pure Swift Protobuf decoder with dynamic model-name learning.
- **OpenCode**: Incremental SQLite3 `rowid` scanning across v1/v2 database schemas with JSON history fallback.

</details>

## Installation

1. Download the latest Universal `Toki-*-universal.dmg` (~2.8 MB) from [GitHub Releases](https://github.com/wwzhuang01/toki/releases/latest) *(optional: verify with `shasum -a 256 -c Toki-*-universal.dmg.sha256`)*.
2. Open the `.dmg` and drag **Toki.app** into **Applications**.
3. Launch **Toki** from Spotlight or `/Applications` — official releases are signed with an Apple Developer ID certificate and notarized by Apple, so macOS Gatekeeper accepts them out of the box.

> [!NOTE]
> For older releases (`v1.0.0` / `v1.0.1`) or ad-hoc local builds, macOS may show a Gatekeeper warning on first launch. Clear the quarantine attribute once with:
> `xattr -dr com.apple.quarantine /Applications/Toki.app`

## Privacy

- **Read-Only Access**: Toki never writes to or modifies your AI tools' directories, databases, or transcripts.
- **Zero Telemetry, Zero Uploads**: Your prompts, code, and conversation history never leave your Mac.
- **Single Optional Network Request**: Fetches the public [LiteLLM model pricing JSON](https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json) once every 24 hours to estimate USD/CNY costs (falls back cleanly to local cache when offline).
- **Isolated Cache**: Incremental scan state and cached pricing stay strictly inside `~/Library/Caches/io.github.wwzhuang01.toki/`.

## CLI & Configuration

### CLI JSON Output

Need usage data for **SketchyBar**, **Raycast**, or shell scripts? Run the bundled binary directly to print structured JSON to `stdout` (`--days` accepts `1`, `7`, or `30`):

```sh
/Applications/Toki.app/Contents/MacOS/Toki --dump-json --days 7
```

Set `TOKI_DATA_HOME=/path/to/home` if you want to inspect an alternate home directory.

### Custom Configuration

Toki works out of the box with zero configuration. To define custom source paths, model aliases, exclusion filters, or custom model rates, create `~/.config/toki/config.json` (or point `TOKI_CONFIG_PATH` / `XDG_CONFIG_HOME` to it).

If `~/.t3/userdata/settings.json` (or `T3CODE_HOME`) exists, Toki also reads compatible `providerInstances`, `usageModelAliases`, `usageModelFilter`, and `usagePriceOverrides` read-only — with `~/.config/toki/config.json` taking precedence when both are present.

<details>
<summary><strong>Example <code>~/.config/toki/config.json</code></strong></summary>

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

## Build from Source

Requires **macOS 14+** and **Swift 6** (Xcode 16+ / Swift 6 toolchain).

```sh
# Run unit tests
swift test

# Build release binary
swift build -c release

# Inspect usage from the locally built CLI
.build/release/Toki --dump-json --days 7

# Package Universal Binary (arm64 + x86_64) .app and .dmg
./scripts/package-app.sh
./scripts/package-dmg.sh
```

<details>
<summary><strong>Build, signing &amp; notarization environment variables</strong></summary>

- `TOKI_ARCHS="arm64"` — build single-arch locally for faster iteration (defaults to `"arm64 x86_64"`).
- `TOKI_BUNDLE_ID="io.github.yourname.toki"` — customize `CFBundleIdentifier`.
- `TOKI_VERSION="1.0.2"` / `TOKI_BUILD_NUMBER="3"` — override `CFBundleShortVersionString` and `CFBundleVersion`.
- `TOKI_CODESIGN_IDENTITY="Developer ID Application: ..."` (or `APPLE_SIGNING_IDENTITY`) — sign with Hardened Runtime and a secure timestamp instead of ad-hoc (`-`).
- `TOKI_NOTARIZE=1` — submit `Toki.app` and `Toki.dmg` to Apple Notary, staple tickets, and verify with `spctl` (requires `APPLE_API_ISSUER`, `APPLE_API_KEY`, and `APPLE_API_KEY_PATH`).
- `TOKI_ZSTD_ARCHIVE=/path/to/zstd-1.5.7.tar.gz` — offline packaging with a pre-downloaded checksum-verified zstd archive.
- `TOKI_DATA_HOME=/path/to/home` — run `--dump-json` against a fixture home directory.

</details>

## FAQ

- **Why does the estimated cost differ from my subscription bill?**
  Toki estimates API-equivalent spend using LiteLLM's public model pricing table. Flat-rate subscriptions (such as Claude Max or ChatGPT Plus/Pro) don't expose billing APIs, so this reflects what your usage would cost at standard API rates. If you use custom proxies or enterprise rates, add `modelAliases` or `priceOverrides` in `config.json`.
- **Why isn't one of my tools showing up?**
  Open **Settings → Sources** to inspect the exact paths Toki is scanning and each provider's live status (`Available`, `Not found`, `Partial`, `Disabled`). For non-standard locations, set the tool's environment variable or add custom directories under `sources` in `config.json`.
- **Does keeping Toki in the menu bar affect battery or memory?**
  No. Toki is a pure native AppKit/SwiftUI app using `FSEvents` directory watching and incremental byte-offset / `rowid` caching, keeping idle CPU and memory footprint near zero.

## Acknowledgements

- [T3 Code](https://github.com/pingdotgg/t3code) — inspiration for local multi-provider usage accounting semantics and configuration compatibility.
- [Magpie](https://github.com/yetone/magpie) — inspiration for the interactive stacked trend chart (`Tokens / Cost / Requests`) and hover breakdown tooltip UX.
- [LiteLLM](https://github.com/BerriAI/litellm) — public model pricing table (`model_prices_and_context_window.json`) used for cost and cache-savings estimation.
- [zstd](https://github.com/facebook/zstd) — fast decompression library bundled for reading `.jsonl.zst` archives (BSD-3-Clause license included in the app bundle).

## Disclaimer

Toki is an independent, unofficial open-source project and is not affiliated with, endorsed by, or sponsored by Anthropic, OpenAI, Google, or OpenCode. All product names and trademarks belong to their respective owners.

## License

[MIT](LICENSE)
