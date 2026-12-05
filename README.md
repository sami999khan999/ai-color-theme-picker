<div align="center">

<img src="icons/icon.png" width="96" alt="">

# Color Theme Picker

**A Chrome extension that turns the page you're on into a Tailwind and shadcn/ui theme.**

It reads the colours of the active tab and asks Gemini for a matching set of shadcn CSS variables, light and dark, checked against WCAG contrast before you copy them.

![Chrome MV3](https://img.shields.io/badge/Chrome-MV3-1a1b26?style=for-the-badge&logo=googlechrome&logoColor=6b8fe0&labelColor=292e42) ![Gemini](https://img.shields.io/badge/Gemini-2.5-1a1b26?style=for-the-badge&logo=googlegemini&logoColor=bb9af7&labelColor=292e42) ![Tailwind](https://img.shields.io/badge/Tailwind-v4-1a1b26?style=for-the-badge&logo=tailwindcss&logoColor=7dcfff&labelColor=292e42) ![JavaScript](https://img.shields.io/badge/JavaScript-no_deps-1a1b26?style=for-the-badge&logo=javascript&logoColor=e0af68&labelColor=292e42)

[**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**How it works**](#how-it-works) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">From a site's colours to a theme you can paste, in one click.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Site-aware analysis</b><br><sub>Collects the tab's computed colours and any shadcn variables it already defines.</sub></td>
    <td width="33%" align="center" valign="top"><b>AI generation</b><br><sub>Gemini 2.5 Flash by default, streamed as it writes, with an optional style prompt.</sub></td>
    <td width="33%" align="center" valign="top"><b>Accessibility check</b><br><sub>Every foreground and background pair is measured against WCAG AA, failures first.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Live preview</b><br><sub>Apply the theme to the page before copying it, and revert with the same button.</sub></td>
    <td align="center" valign="top"><b>Every format</b><br><sub>OKLCH, HEX, RGB, HSL or LCH, as <code>:root</code> and <code>.dark</code>, Tailwind v4 or JSON.</sub></td>
    <td align="center" valign="top"><b>Private by design</b><br><sub>Talks to the Gemini API and nothing else: no backend, no analytics, nothing fetched.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">The built extension is committed in <code>release/</code>: load it as it is.</p>

> [!NOTE]
> Needs Chrome and a Gemini API key (free from Google AI Studio). Node 18+ only to rebuild.

```sh
git clone https://github.com/sami999khan999/ai-color-theme-picker.git
# chrome://extensions → Developer mode → Load unpacked → pick release/
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Usage</h3>
<p align="center">A theme for any site in four steps.</p>

<table>
  <tr>
    <td width="25%" align="center" valign="top"><b>1 &nbsp;·&nbsp; Add a key</b><br><sub>Open the popup, click the gear and save a Gemini key under any name.</sub></td>
    <td width="25%" align="center" valign="top"><b>2 &nbsp;·&nbsp; Describe it</b><br><sub>Optionally write a style prompt and pick the colour format you want.</sub></td>
    <td width="25%" align="center" valign="top"><b>3 &nbsp;·&nbsp; Generate</b><br><sub>Press Generate (or Ctrl+Enter) and watch the CSS stream in.</sub></td>
    <td width="25%" align="center" valign="top"><b>4 &nbsp;·&nbsp; Use it</b><br><sub>Preview it on the page, then copy or export either block.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">How it works</h3>
<p align="center">Plain browser JavaScript, concatenated into one bundle; no runtime dependencies.</p>

```mermaid
flowchart LR
  P["Popup"] -->|activeTab| T["Page colours"]
  P -->|prompt + palette| G["Gemini API"]
  G -->|streamed CSS| P
  P --> C["WCAG check"] --> O["Copy · export · preview"]
```

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Colour extraction</b><br><sub>Runs only on the tab you're on, only when you click Generate, via <code>activeTab</code>.</sub></td>
    <td width="33%" align="center" valign="top"><b>Normalising</b><br><sub>Every CSS colour format goes to sRGB hex through a canvas, with a regex fallback.</sub></td>
    <td width="33%" align="center" valign="top"><b>Local storage</b><br><sub>Settings and keys stay in <code>chrome.storage.local</code>, unencrypted, on your machine.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">Edit <code>src/</code>, rebuild, commit <code>release/</code> with it.</p>

```sh
npm install           # linting and tests only
npm run build         # src/ → release/popup.js (byte-identical every time)
npm test              # node:test suites
npm run lint          # ESLint
npm run check:build   # fail if the committed build is stale
npm run verify        # build, lint and test
```

```
src/shared/      icons, utilities, the colour extractor injected into the page
src/popup/       state, UI, API keys, the generator, start-up
release/         the extension Chrome loads (built, committed)
test/            node:test suites for the pure logic
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Color Theme Picker</h3>
<p align="center"><a href="#color-theme-picker">Back to top</a> &nbsp;·&nbsp; <a href="CONTRIBUTING.md">Contributing</a> &nbsp;·&nbsp; <a href="https://github.com/sami999khan999/ai-color-theme-picker/issues">Report an issue</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a> &nbsp;·&nbsp; <a href="LICENSE">MIT licence</a></sub></p>
