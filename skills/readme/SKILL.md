---
name: readme
description: Create, update, or review a repository's README.md with accurate shields, real local visuals, and a concise structure tailored to the project variant. Use when asked to write a README, modernize an existing one, audit README accuracy and links, or generate repo documentation that stays short and truthful.
---

# README

Generate or review a repository README that is accurate, visual, and short. Inspect the repository first; never invent facts, versions, screenshots, or links.

## 1. Repo discovery

Before writing, check:

- Visibility: public vs. private, and whether Issues are enabled (`gh repo view --json isPrivate,hasIssuesEnabled,defaultBranchRef,licenseInfo,url` or the repo page).
- License: read the actual license file (`LICENSE`, `LICENSE.txt`, `LICENSE.md`) and name it exactly.
- Default branch, live/demo URL, and docs directory (`docs/`, `Documentation/`, etc.).
- Existing image assets to reuse: `docs/assets/`, `docs/images/`, `public/`, `images/`, `assets/`. Inspect them to confirm they are current and do not reference a different project.

## 2. Real tech stack and versions

Read manifests instead of guessing: `package.json`, `Cargo.toml`, `Package.swift`, `pyproject.toml`, `go.mod`, `pom.xml`, `*.csproj`, `Gemfile`, `composer.json`, lockfiles. Only show technologies that are actually used, and take version numbers from those files. If a version is unknown, omit it rather than fabricating one.

## 3. Shields

Use inline HTML inside centered blocks; Markdown reference-style links inside raw HTML blocks break inconsistently on GitHub.

```html
<p>
  <a href="https://github.com/OWNER/REPO/stargazers"><img src="https://img.shields.io/github/stars/OWNER/REPO?style=for-the-badge" alt="GitHub stars"></a>
</p>
```

- Default `style=for-the-badge`; use `flat` only when requested.
- Row 1, public repo: `stars`, `issues` (only if Issues are enabled), `license` (only if a license file exists), `platforms`.
- Row 1, private or WIP repo: `status` (e.g. `in progress`), `platforms`, `repo: private`. Do not link to issue pages that do not exist.
- Row 2: versioned tech stack shields placed directly below Row 1, never buried mid-page.
- Shields.io encoding: spaces `%20` (or `_`), literal `-` as `--`, literal `_` as `__`, `|` as `%7C`. Set `logo` and a readable `logoColor` for contrast against the badge color.

## 4. Visuals

- Prefer real screenshots, banners, GIFs, or short WebP clips. If a clip is used, provide a `.poster.jpg` fallback.
- Put a full-width hero visual before the prose. When multiple visuals exist, use either a 2-up `width="49%"` gallery with a caption or a 2-column `<table>` of feature rows using `<picture>` with a WebP source and poster fallback.
- Use an 80–120px icon or a full-width banner, not both at full size.
- Never commit broken or placeholder image paths. If a slot has no real asset, omit it and tell the user which visuals are missing.

## 5. Variant and target length

- Full app: ~80–150 lines. Hero visual, 2-up gallery or feature rows, quick start, develop commands.
- Library / CLI: ~60–110 lines. Install command and minimal usage snippet first, then features and API link.
- Idea / Parked: ~50–90 lines. Status callout, approach or decision table, roadmap; no fake install commands.

## 6. Anti-bloat and hygiene

Do not include:

- Top-of-page anchor links or anchor workarounds.
- A table of contents unless the README exceeds ~200 lines.
- A duplicate `Built With` section buried mid-page.
- Third-party contributor avatar widgets.
- Twitter/LinkedIn/email contact boilerplate.
- Filler prerequisites such as `npm install npm@latest -g`.
- Generic acknowledgments lists or attribution wording such as "copied from" or "inspired by".
- Unused reference-style link definitions.

## 7. Verification checklist

- Every local image and file link resolves on disk (verify paths and casing).
- Zero placeholder strings remain: `project-name`, `OWNER/REPO`, `example.com`, `YYYY-MM-DD`, or a wrong repo owner/name.
- Shield links match real repository capabilities: no Issues badge or issue links when Issues are disabled; license names match the license file.
- `git diff` stays concise, accurate, and within the target line range for the variant.
