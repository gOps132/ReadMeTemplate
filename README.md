<div align="center">

<p align="center">
  <img src="images/logo.png" alt="ReadMeTemplate icon" width="96" height="96">
</p>

<h1>ReadMeTemplate</h1>

<p>A modern, copy-paste README template with centered shields, clear visual slots, and an agent skill for generating repository READMEs that stay short and accurate.</p>

<p>
  <a href="https://github.com/gOps132/ReadMeTemplate/stargazers"><img src="https://img.shields.io/github/stars/gOps132/ReadMeTemplate?style=for-the-badge" alt="GitHub stars"></a>
  <a href="https://github.com/gOps132/ReadMeTemplate/network/members"><img src="https://img.shields.io/github/forks/gOps132/ReadMeTemplate?style=for-the-badge" alt="GitHub forks"></a>
  <a href="https://github.com/gOps132/ReadMeTemplate/blob/main/LICENSE.txt"><img src="https://img.shields.io/github/license/gOps132/ReadMeTemplate?style=for-the-badge" alt="The Unlicense"></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown">
  <img src="https://img.shields.io/badge/Shields.io-181717?style=for-the-badge&logo=shieldsdotio&logoColor=white" alt="Shields.io">
  <img src="https://img.shields.io/badge/Agent%20Skill-6b7280?style=for-the-badge" alt="Agent Skill">
</p>

<p>
  <a href="BLANK_README.md">Template</a> &middot;
  <a href="skills/readme/SKILL.md">Agent Skill</a> &middot;
  <a href="CHANGELOG.md">Changelog</a>
</p>

</div>

## Quick Start

Copy `BLANK_README.md` into your repository, then replace the placeholder owner, repository name, visuals, and commands. Or install the agent skill so an assistant can generate and review READMEs for you:

```sh
mkdir -p .agents/skills # or .claude/skills
cp -R skills/readme .agents/skills/
```

## What is in it

- **Portable header**: centered title and pitch, full-width banner or compact icon guidance, plus a four-link bar for Demo, Docs, Report Bug, and Request Feature.
- **Two shield rows**: repository status shields on top (public defaults with a private/WIP swap-in block) and versioned tech stack shields directly beneath.
- **Visual slots**: full-width hero visual before prose, a 2-up `49%` screenshot gallery, and a commented 2-column feature table with WebP clips and `.poster.jpg` fallbacks.
- **Lean structure**: `Quick Start`, `What it does`, `Develop`, `Roadmap`, and a one-line footer; the old table of contents, top links, contributor widget, contact block, and generic acknowledgments are gone.

## Variants

| Variant | Target length | Focus |
| --- | --- | --- |
| Full app | ~80–150 lines | Hero visual, 2-up gallery or feature rows, quick start, develop commands |
| Library / CLI | ~60–110 lines | Install command and minimal usage snippet first, then features and API link |
| Idea / Parked | ~50–90 lines | Status callout, approach or decision table, roadmap, no fake install steps |

## License

Released into the public domain under the [Unlicense](LICENSE.txt).
