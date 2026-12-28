<div align="center">

<img src="assets/license-finder-logo.png" alt="License Finder logo" width="200">

# License Finder

**Instantly find the right open-source license — for developers who don't want to read walls of legal text.**

![HTML](https://img.shields.io/badge/-HTML-E34F26?logo=html5&logoColor=white)

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

</div>

---

## What it does

License Finder is a single-file HTML tool that helps developers quickly identify and choose the right open-source license for their projects. Instead of trawling through lengthy legal documents, you answer a short quiz and get a direct recommendation — including dual-licensing options like AGPL + commercial for projects that need them.

## Features

- Quiz-driven license recommendation — answer a few questions, get a result
- Includes AGPL + commercial dual-licensing as a quiz option
- Per-license template folders linked directly from the tool
- Single-file, zero-dependency — just open `index.html`

## Tech Stack

| Layer | Choice |
|---|---|
| Frontend | Single-file HTML |

## Screenshots

![License Finder quiz: question 1 of 6 with five answers and a scale from permissive to restricted](docs/screenshots/quiz.png)

![License Finder results: MIT License as best fit, with a comparison row and copy and download buttons](docs/screenshots/results.png)

## Quick Start

No install needed. Clone the repo and open the file:

```bash
git clone https://github.com/TheBooleanJulian/license-finder
cd license-finder
open index.html
```

## Status / Roadmap

- [x] Quiz-driven license finder working
- [x] AGPL + commercial dual-licensing option
- [x] Per-license template folders
- [x] Copy-to-clipboard for license text
- [ ] License comparison view

## Changelog

- **July 2026** — Added per-license template folders and linked them from the tool; made the commercial license agreement template project-agnostic
- **July 2026** — Added AGPL + commercial dual-licensing option to the quiz; dual-licensed the project itself under AGPLv3 + commercial
- **July 2026** — Initial release with single-file license finder tool

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

See also the [commercial licence agreement template](COMMERCIAL-LICENSE-AGREEMENT-TEMPLATE.md).

Contributing? See [CONTRIBUTING.md](CONTRIBUTING.md) and [CLA.md](CLA.md). Project name and branding usage is covered in [TRADEMARKS.md](TRADEMARKS.md).

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
