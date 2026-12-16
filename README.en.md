# Motion Design

**Time motion so the viewer knows where to look.**

Codex · LottieFiles · 1.0.0 · [Русский](README.md)

[Features](#features) · [Installation](#install) · [Commands](#commands) · [FAQ](#faq)

<a name="features"></a>

## What Motion Design does

Choose timing, motion paths and easing for an interface or a video scene.

```text
$motion-design A heading, a chart and a result appear together.
Suggest a sequence and timings without writing code.
```

Expect an ordered sequence with durations and an explanation of where attention should land.

## Why use it

When the takeaway appears while the chart is still drawing, viewers may see the number but miss the reason. Show the data, highlight the relevant point, then reveal the result.

## How it works

1. Define the action and what viewers should notice.
2. Choose motion style, duration and easing.
3. Sequence events and check for competing cues.

<a name="install"></a>

## Installation

```text
Install in Codex from https://github.com/NGerasimoB/motion-design, branch main.
Copy SKILL.md, director/, patterns/, reference/ and LICENSE from the root
to $CODEX_HOME/skills/motion-design/. Preserve local edits.
Verify discovery without rendering video.
```

<details>
<summary><strong>Requirements</strong></summary>

Codex is enough for review. Implementation uses your project’s tools, such as CSS, GSAP, Lottie or Remotion.

</details>

<details>
<summary><strong>Manual installation</strong></summary>

Extract the [ZIP](https://github.com/NGerasimoB/motion-design/archive/refs/heads/main.zip) into `~/.codex/skills/motion-design/`. Place `director/`, `patterns/` and `reference/` next to `SKILL.md`.

</details>

<details>
<summary><strong>Verify, update and uninstall</strong></summary>

Select `$motion-design` in a new chat and try the first prompt. Save local edits and replace the skill folder to update. Remove only that folder to uninstall.

</details>

<a name="commands"></a>

## Commands

| Request | Result |
|---|---|
| `$motion-design Why does this menu disappear abruptly?` | Timing and easing review |
| `$motion-design Stagger five cards` | Sequence and delays |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Is this a video editor?</strong></summary>

No. Use a tool such as [Media Studio](https://github.com/NGerasimoB/media-studio) for editing and export.

</details>

<details>
<summary><strong>Do I need Lottie for CSS?</strong></summary>

No. Timing and easing recommendations apply to CSS too.

</details>

<details>
<summary><strong>Change history</strong></summary>

2026-12-17 · LottieFiles version 1.0.0 packaged with a bilingual guide.

</details>

<details>
<summary><strong>Technical documentation</strong></summary>

[SKILL.md](SKILL.md) · [Director](director/) · [Patterns](patterns/) · [Reference](reference/)

</details>

<details>
<summary><strong>License and source</strong></summary>

[MIT](LICENSE) · © 2025 LottieFiles · [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill/tree/d77a9fc8cb371cab1ba5420df5bfd232cd14c9bb/skills/motion-design)

</details>

---

Skill by LottieFiles · [NGerasimoB catalog](https://github.com/NGerasimoB)
