<!-- Replace placeholders, delete unused commented blocks, and link only to files, images, and URLs that exist. -->
<div align="center">

<!-- Header visual: use either a full-width banner OR an 80-120px icon, not both at full size. -->
<!-- Banner: <p align="center"><img src="docs/assets/banner.png" alt="project-name banner" width="100%"></p> -->
<!-- Icon: <p align="center"><img src="docs/assets/icon.png" alt="project-name icon" width="96" height="96"></p> -->

<h1>project-name</h1>

<p>One or two concise sentences describing what it does, who it is for, and why it is useful.</p>

<!-- Row 1: repository and status shields. Inline tags stay reliable inside raw HTML blocks on GitHub. -->
<!-- Active block: public repositories with Issues enabled and a license file. -->
<p>
  <a href="https://github.com/owner/repo/stargazers"><img src="https://img.shields.io/github/stars/owner/repo?style=for-the-badge" alt="GitHub stars"></a>
  <a href="https://github.com/owner/repo/issues"><img src="https://img.shields.io/github/issues/owner/repo?style=for-the-badge" alt="Open issues"></a>
  <a href="https://github.com/owner/repo/blob/main/LICENSE"><img src="https://img.shields.io/github/license/owner/repo?style=for-the-badge" alt="License"></a>
  <img src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-0a0a0a?style=for-the-badge" alt="Platforms">
</p>
<!-- Swap-in block: private or WIP repositories (replace the public block above).
<p>
  <img src="https://img.shields.io/badge/status-in%20progress-f59e0b?style=for-the-badge" alt="Status: in progress">
  <img src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-0a0a0a?style=for-the-badge" alt="Platforms">
  <img src="https://img.shields.io/badge/repo-private-6b7280?style=for-the-badge" alt="Repository: private">
</p>
-->

<!-- Row 2: versioned tech stack shields, always directly under Row 1. Match real manifest versions. -->
<p>
  <a href="https://react.dev"><img src="https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19"></a>
  <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5"></a>
  <a href="https://tailwindcss.com"><img src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4"></a>
  <a href="https://www.rust-lang.org"><img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"></a>
</p>

<!-- Compact link bar: keep only links that exist today. -->
<p>
  <a href="https://example.com">Demo</a> &middot;
  <a href="docs/">Docs</a> &middot;
  <a href="https://github.com/owner/repo/issues/new?labels=bug">Report Bug</a> &middot;
  <a href="https://github.com/owner/repo/issues/new?labels=enhancement">Request Feature</a>
</p>

</div>

<!-- Optional status callout for active work or early-stage projects.
> **Status (YYYY-MM-DD):** What works today, what is next, and any temporary limitation.
-->

<!-- Full-width hero visual before prose. Replace with a real screenshot or demo clip. -->
<p align="center"><img src="docs/assets/hero.jpg" alt="project-name main screen" width="100%"></p>

## Quick Start

Requires Node.js 20+ and pnpm (replace with your real prerequisite in one line).

```sh
git clone https://github.com/owner/repo.git
cd repo
pnpm install
pnpm dev
```

## What it does

- **Core capability**: one line on the primary thing it solves.
- **Differentiator**: one line on what makes the workflow faster or simpler.
- **Output**: one line on what the user gets at the end.

<!-- Option A: 2-up screenshot gallery when you have two strong visuals. -->
<p align="center">
  <img src="docs/assets/gallery-1.png" alt="Dashboard overview" width="49%">
  <img src="docs/assets/gallery-2.png" alt="Editor detail" width="49%">
</p>
<p align="center"><sub>Left: dashboard overview. Right: editor detail.</sub></p>

<!-- Option B: 2-column feature rows with copy on the left and WebP media with poster fallback on the right (comment out Option A to use).
<table>
  <tr>
    <td width="50%" valign="middle">
      <h3>Feature one</h3>
      <p>Short sentence on what the feature does and why it matters.</p>
      <p><a href="docs/">Docs &rarr;</a></p>
    </td>
    <td width="50%">
      <picture>
        <source srcset="docs/assets/feature-1.webp" type="image/webp">
        <img src="docs/assets/feature-1.poster.jpg" alt="Feature one" width="100%">
      </picture>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="middle">
      <h3>Feature two</h3>
      <p>Short sentence on the second highlight and the outcome it unlocks.</p>
      <p><a href="docs/">Docs &rarr;</a></p>
    </td>
    <td width="50%">
      <picture>
        <source srcset="docs/assets/feature-2.webp" type="image/webp">
        <img src="docs/assets/feature-2.poster.jpg" alt="Feature two" width="100%">
      </picture>
    </td>
  </tr>
</table>
-->

## Develop

```sh
pnpm test
pnpm build
```

More setup, architecture, and release notes live in [`docs/`](docs/).

## Roadmap

- [x] Initial public release
- [ ] Next milestone feature
- [ ] Documentation and examples pass

---

Built by [owner](https://github.com/owner) · [MIT license](LICENSE) · Credits to any named dependencies or assets.
