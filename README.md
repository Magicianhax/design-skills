<div align="center">

# Design Skills

**Portable `SKILL.md` playbooks for graphic design styles, 3D/video prompting, Swiss motion reels, and short-form explainer formats.**

Works with **Cursor**, **Claude Code**, **OpenAI Codex**, **OpenCode**, **ChatGPT**, and any agent that reads `SKILL.md` folders.

![Skills](https://img.shields.io/badge/skills-4-111111?style=flat-square)
![Format](https://img.shields.io/badge/format-SKILL.md-111111?style=flat-square)
![Compatible](https://img.shields.io/badge/agents-Cursor%20%7C%20Claude%20%7C%20Codex%20%7C%20OpenCode-111111?style=flat-square)

</div>

---

## Visual showcase

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/swiss-motion-preview.gif" alt="Swiss motion reel preview" width="240" /><br />
      <sub><strong>swiss-motion-breakdown</strong> — 11-beat 9:16 Swiss/brutalist motion grammar</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/pov-reel-preview.gif" alt="POV nostalgia reel preview" width="240" /><br />
      <sub><strong>3d-and-video-prompt-keywords</strong> — 2D-in-real-world POV multi-shot reel</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/named-styles-showcase.png" alt="Same rangefinder camera rendered in Risograph, Swiss, Grainy blur and Computer vision styles" width="360" /><br />
      <sub><strong>named-design-styles</strong> — one subject, 4 copy-ready style prompts, and the vague words each one replaces</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/educational-reel-preview.gif" alt="Educational reel formats preview: keyword wipe and don't say X, say Y split screen" width="400" /><br />
      <sub><strong>educational-reel-formats</strong> — before/after keyword wipe and 50/50 split-screen "don't say X, say Y" reels</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>View full reel contact sheets</strong></summary>
<br />
<p align="center">
  <img src="assets/swiss-motion-sheet.png" alt="12-beat Swiss motion contact sheet" width="100%" /><br />
  <sub>12-frame breakdown of the Swiss/brutalist vertical motion study</sub>
</p>
<p align="center">
  <img src="assets/pov-reel-sheet.jpg" alt="5-shot nostalgia POV reel contact sheet" width="100%" /><br />
  <sub>5-shot hard-cut breakdown of the cel-shaded POV sunset reel with subtitles</sub>
</p>
<p align="center">
  <img src="assets/educational-reel-sheet.png" alt="Educational reel formats keyframes: before, mid-wipe, all 10 on, split-screen explainer" width="100%" /><br />
  <sub>Keyframe sheet: baseline draft with intro hook, mid-wipe at STEP 04 / 10, ALL 10 ON, and the split-screen style naming explainer</sub>
</p>
</details>

---

## What is a skill?

A **skill** is a small folder containing a `SKILL.md` file (YAML `name` + `description` frontmatter, followed by Markdown instructions). Instead of stuffing every design rule into every prompt, your AI agent reads the short description and automatically loads the full playbook only when a task matches—or you can call it directly (for example `/named-design-styles` or `@named-design-styles`).

## Included skills

| Skill | Path | What it teaches your agent | Try asking |
| --- | --- | --- | --- |
| **Named design styles** | [`skills/named-design-styles`](skills/named-design-styles/SKILL.md) | 37 established graphic design styles (Grainy blur, Risograph, Swiss, Y2K, Computer vision, Naive, Acid, etc.), the vague words to avoid, copy-ready `[subject]` prompts, and meme notes. | *"Give me 3 poster concepts for a fintech launch using named design styles."* |
| **3D & video prompt keywords** | [`skills/3d-and-video-prompt-keywords`](skills/3d-and-video-prompt-keywords/SKILL.md) | 10 Three.js/WebGL rendering upgrades (IBL, PCSS, GTAO, flow-map water, volumetric god rays, bloom), cinema optics terms, and keyword-stacked vs. storyboarded prompt modes. | *"Upgrade this 3D scene prompt with technical rendering keywords—no shot list."* |
| **Swiss motion breakdown** | [`skills/swiss-motion-breakdown`](skills/swiss-motion-breakdown/SKILL.md) | 11-beat 9:16 vertical Swiss/brutalist motion spec (`1080×1920`, `30fps`), corner HUD labels, expo-out easing (`1 - 2^-10t`), frame snapping, and resolution/margin checks. | *"Build a 9:16 product reveal reel following the Swiss motion breakdown."* |
| **Educational reel formats** | [`skills/educational-reel-formats`](skills/educational-reel-formats/SKILL.md) | Two proven short-form vertical explainer templates: before/after keyword wipe upgrades and 50/50 split-screen *"don't say X, say Y"* style reels. | *"Script a 40-second keyword upgrade reel showing 10 prompt improvements."* |

---

## Quick install (copy & paste)

### Universal CLI (`npx skills`)

Install all four skills in one command (works with Cursor, Claude Code, Codex, OpenCode, and other Agent Skills tools):

```bash
# Install all 4 skills into the current project
npx skills add Magicianhax/design-skills

# Install globally (available in every project)
npx skills add Magicianhax/design-skills -g

# Install one specific skill
npx skills add Magicianhax/design-skills --skill named-design-styles
```

Target a specific agent directly with `-a`:

```bash
# Cursor
npx skills add Magicianhax/design-skills -a cursor -g

# Claude Code
npx skills add Magicianhax/design-skills -a claude-code -g

# OpenAI Codex
npx skills add Magicianhax/design-skills -a codex -g
```

---

### Manual install by IDE / agent

Clone once and copy the `skills/*` folders into the path your tool reads.

#### Cursor

```bash
# Project install (.cursor/skills/ — share with your repo)
git clone --depth 1 https://github.com/Magicianhax/design-skills.git /tmp/design-skills \
  && mkdir -p .cursor/skills \
  && cp -R /tmp/design-skills/skills/* .cursor/skills/ \
  && rm -rf /tmp/design-skills

# Global install (~/.cursor/skills/ — every project + syncs to Cloud Agents)
git clone --depth 1 https://github.com/Magicianhax/design-skills.git /tmp/design-skills \
  && mkdir -p ~/.cursor/skills \
  && cp -R /tmp/design-skills/skills/* ~/.cursor/skills/ \
  && rm -rf /tmp/design-skills
```

#### Claude Code

```bash
# Project install (.claude/skills/)
git clone --depth 1 https://github.com/Magicianhax/design-skills.git /tmp/design-skills \
  && mkdir -p .claude/skills \
  && cp -R /tmp/design-skills/skills/* .claude/skills/ \
  && rm -rf /tmp/design-skills

# Global install (~/.claude/skills/)
git clone --depth 1 https://github.com/Magicianhax/design-skills.git /tmp/design-skills \
  && mkdir -p ~/.claude/skills \
  && cp -R /tmp/design-skills/skills/* ~/.claude/skills/ \
  && rm -rf /tmp/design-skills
```

#### OpenCode

```bash
# Project install (.opencode/skills/)
git clone --depth 1 https://github.com/Magicianhax/design-skills.git /tmp/design-skills \
  && mkdir -p .opencode/skills \
  && cp -R /tmp/design-skills/skills/* .opencode/skills/ \
  && rm -rf /tmp/design-skills

# Global install (~/.config/opencode/skills/)
git clone --depth 1 https://github.com/Magicianhax/design-skills.git /tmp/design-skills \
  && mkdir -p ~/.config/opencode/skills \
  && cp -R /tmp/design-skills/skills/* ~/.config/opencode/skills/ \
  && rm -rf /tmp/design-skills
```

#### OpenAI Codex & other `SKILL.md`-compatible tools

Codex (CLI, IDE extension, and app) and most other Agent Skills tools read `.agents/skills/` (project) and `~/.agents/skills/` (global). Cursor and OpenCode also read these folders for cross-tool compatibility.

```bash
# Project install (.agents/skills/ — works across Codex, Cursor, OpenCode, and more)
git clone --depth 1 https://github.com/Magicianhax/design-skills.git /tmp/design-skills \
  && mkdir -p .agents/skills \
  && cp -R /tmp/design-skills/skills/* .agents/skills/ \
  && rm -rf /tmp/design-skills

# Global install (~/.agents/skills/)
git clone --depth 1 https://github.com/Magicianhax/design-skills.git /tmp/design-skills \
  && mkdir -p ~/.agents/skills \
  && cp -R /tmp/design-skills/skills/* ~/.agents/skills/ \
  && rm -rf /tmp/design-skills
```

#### ChatGPT (Web / Custom GPTs / Projects)

ChatGPT web does not scan local `SKILL.md` folders directly. To use these skills in ChatGPT:

1. Download any `SKILL.md` file from [`skills/`](skills/) (or run `git clone https://github.com/Magicianhax/design-skills.git`).
2. Upload the `SKILL.md` file(s) to your **Project Files** or a **Custom GPT's Knowledge** tab—or paste one skill's Markdown into **Custom Instructions**.
3. For **OpenAI Codex** (desktop/CLI/IDE), use the `.agents/skills/` command above.

#### Install a single skill with `curl`

Replace `named-design-styles` with any skill folder name (`named-design-styles`, `3d-and-video-prompt-keywords`, `swiss-motion-breakdown`, or `educational-reel-formats`):

```bash
SKILL="named-design-styles"
TARGET=".cursor/skills" # or .claude/skills, .opencode/skills, .agents/skills
mkdir -p "$TARGET/$SKILL"
curl -fsSL "https://raw.githubusercontent.com/Magicianhax/design-skills/main/skills/$SKILL/SKILL.md" \
  -o "$TARGET/$SKILL/SKILL.md"
```

---

## Repository structure

```text
design-skills/
├── README.md
├── assets/
│   ├── swiss-motion-preview.gif
│   ├── swiss-motion-sheet.png
│   ├── pov-reel-preview.gif
│   ├── pov-reel-sheet.jpg
│   ├── named-styles-showcase.png
│   ├── educational-reel-preview.gif
│   └── educational-reel-sheet.png
└── skills/
    ├── named-design-styles/SKILL.md
    ├── 3d-and-video-prompt-keywords/SKILL.md
    ├── swiss-motion-breakdown/SKILL.md
    └── educational-reel-formats/SKILL.md
```

---

## License

Free to copy, adapt, and use in your own projects and agent setups.
