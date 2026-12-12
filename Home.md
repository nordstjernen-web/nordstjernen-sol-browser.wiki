Nordstjernen Sol is an independent web browser written in C, started in 2026 and focused on modern HTML, CSS and JavaScript standards. It does not embed Gecko, WebKit or Blink. It is licensed under GPL-3.0-or-later.

This wiki is a starting point. The reference documentation lives in the repository's [docs/](https://github.com/nordstjernen-web/nordstjernen-sol-browser/tree/main/docs) directory, indexed in [docs/README.md](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/README.md); the most useful entries are linked below.

## At a glance

* **Its own engine.** An HTML5 parser in safe Rust, the project's own CSS cascade and layout, an in-tree heap-hardened fork of QuickJS for JavaScript, and WAMR for WebAssembly.
* **Tabs in sandboxed renderer processes.** Each tab's engine runs in its own process behind an IPC and shared-memory boundary. On Linux renderers are confined with seccomp and Landlock, on macOS with a Seatbelt profile, on Windows with process mitigation policies.
* **No JIT.** Neither the JavaScript nor the WebAssembly engine generates machine code, and each renderer's JavaScript heap is a 4 GB cage with guard regions.
* **Measured against the specifications.** Coverage is tracked section by section against the WHATWG HTML standard and by running the whole of web-platform-tests and test262.
* **Small enough to read.** About 315,000 lines of project C and 9,000 lines of Rust, excluding vendored libraries.
* **Drivable.** A built-in MCP server and a WebDriver endpoint let agents and test tools control the browser.

## Download

| Platform | Where |
|----------|-------|
| Windows 10 (1809 or later), x64 | [Microsoft Store](https://apps.microsoft.com/detail/9nw8t7w5z4pl) |
| Android 14 or later | [Google Play](https://play.google.com/store/apps/details?id=org.nordstjernen.WebBrowser) |
| macOS (Apple Silicon) | notarised `.dmg` on [GitHub Releases](https://github.com/nordstjernen-web/nordstjernen-sol-browser/releases/latest) |
| Debian 13, Ubuntu 26.04, Fedora 45 | `.deb` and `.rpm` packages on [GitHub Releases](https://github.com/nordstjernen-web/nordstjernen-sol-browser/releases/latest) |
| Other Linux (x86_64, glibc) | `.AppImage` or portable `.zip` on [GitHub Releases](https://github.com/nordstjernen-web/nordstjernen-sol-browser/releases/latest) |
| openSUSE | [`home:andreasrosdal/nordstjernen`](https://build.opensuse.org/package/show/home:andreasrosdal/nordstjernen) on the openSUSE Build Service |
| npm | `sudo npm install -g nordstjernen-browser` (no `sudo` on Windows); see [npm.md](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/npm.md) |
| PyPI | `pip install nordstjernen-browser`; see [pip.md](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/pip.md) |
| Alpine, Arch, FreeBSD, NetBSD | build from source; see the build pages below |

## Using the browser

* [Controls](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Controls.md): keyboard, mouse and touch controls
* [Printing](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/printing.md): printing to paper or PDF
* [Media](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/media.md): how video and audio play
* [Proxies and VPNs](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Proxy.md)
* [Extensions](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/extensions.md) and [installing uBlock Origin Lite](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/ublock-origin-lite.md)
* [Passkeys and security keys](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/webauthn.md)
* [Privacy policy](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/privacy-policy.md): what the browser does and does not collect

## Building and packaging

* [Dependencies](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Dependencies.md): required and optional libraries with minimum versions
* By platform: [Linux](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Linux.md) · [Windows](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Windows.md) · [macOS](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/macOS.md) · [Android](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Android.md)
* By distribution: [Debian](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Debian.md) · [Ubuntu](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Ubuntu.md) · [openSUSE](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/opensuse.md) · [Arch](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Arch.md) · [Alpine](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Alpine.md)
* [Nightly builds](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Nightly.md)
* [Embedding the engine in a C application](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Embedding.md)

## Automation

* [Remote control](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/remote-control.md): drive the browser from a local agent through the MCP server (`nordstjernen --mcp`)
* [WebDriver](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/webdriver.md): Selenium, WebdriverIO and other clients (`nordstjernen --webdriver`)

## How it works

* [Direction](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Direction.md): who the browser is for and the architectural commitments
* [Software architecture](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Software-Architecture.md): the whole system, from the process model down to each subsystem
* [Security model](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/security-model.md) and [heap hardening](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/heap-hardening.md)
* [Rendering](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Rendering.md) · [Threading](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/threading.md) · [Preloading](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/preloading.md) · [Cookies](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/cookies.md)
* [The JavaScript engine](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/quickjs.md) · [WebAssembly](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/webassembly.md) · [WebGL](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/webgl.md) · [WebGPU](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/webgpu.md)

## Standards and testing

* [HTML compatibility](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/HTML-compatibility.md): section-by-section WHATWG HTML coverage
* [CSS compatibility](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/CSS-compatibility.md)
* [Running web-platform-tests](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/wpt.md) and the [tracked scores](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/wpt-scores.md)
* [Benchmarking](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/Benchmarking.md) and the [site benchmark](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/sitebench.md)
* [Browser games](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/docs/games.md): which play and which do not

## The browser variants

| Browser | What it is |
|---------|------------|
| **[Nordstjernen Sol](https://github.com/nordstjernen-web/nordstjernen-sol-browser)** (this project) | the full browser: tabs in sandboxed renderer processes, builds for desktop and Android |
| [Northstar Web Browser](https://github.com/nordstjernen-web/northstar-web-browser) | the GPL-only minimalist edition: one process, one page per window ([wiki](https://github.com/nordstjernen-web/northstar-web-browser/wiki)) |
| [Southstar](https://github.com/nordstjernen-web/southstar-browser) | this browser rewritten in Rust |
| [Weststar](https://github.com/nordstjernen-web/weststar-sdl-browser) | a fork of Northstar on SDL instead of GTK, with its own rasterizer and text layout |

## Reporting problems

* Bugs and site-compatibility problems: [open an issue](https://github.com/nordstjernen-web/nordstjernen-sol-browser/issues). The page URL and the version shown on `about:nordstjernen` help most.
* Security issues: follow [SECURITY.md](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/SECURITY.md) rather than filing a public issue.

## Links

* Source: https://github.com/nordstjernen-web/nordstjernen-sol-browser
* Homepage: https://nordstjernen.org
* Releases: https://github.com/nordstjernen-web/nordstjernen-sol-browser/releases · [Changelog](https://github.com/nordstjernen-web/nordstjernen-sol-browser/blob/main/Changelog.md)
