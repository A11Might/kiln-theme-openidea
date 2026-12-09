# Kiln Theme for OpenIDEA

OpenIDEA port of [danvega/kiln-theme](https://github.com/danvega/kiln-theme) — a warm dark and light theme: charcoal and cream surfaces, a clay orange accent, and calm, earthy syntax colors.

![Kiln Light](images/screenshot-light.webp)

![Kiln Dark](images/screenshot-dark.webp)

## What this is

The original Kiln Theme targets JetBrains IDEs (IntelliJ IDEA 2026.2+, Islands UI). This port brings it to [OpenIDEA](https://openidea.sh), an IntelliJ IDEA-inspired open source IDE:

- **Editor color schemes** come from the original theme files, converted by OpenIDEA's built-in IntelliJ theme importer (95 editor/terminal/ANSI tokens per variant).
- **UI tokens** were re-mapped by hand onto OpenIDEA's native CSS token system (89 tokens per variant), reproducing the original's frame, dialog, popup, stripe, tab, toolbar and selection colors from the Kiln palette.

Faithful to the original: popups and input fields stay white on the cream UI, exactly as designed upstream.

## Install

In OpenIDEA: **设置 › 插件 › 从文件导入 IntelliJ 主题…** is only for IntelliJ-format files — for this native port:

1. Download `hqh.kiln-theme-<version>.oiplugin` from [Releases](../../releases/latest).
2. Open it with OpenIDEA, or install from the plugin market if listed there (search "Kiln").
3. Open **设置 › 外观与行为 › 外观 › 主题** and pick **Kiln Light** or **Kiln Dark**.

## License

MIT — the original theme and this port are both MIT licensed. See [LICENSE](LICENSE) (© Dan Vega). This port keeps the original palette and design; attribution belongs to [Dan Vega](https://github.com/danvega).
