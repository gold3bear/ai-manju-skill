# AI Manju Skill

AI Manju Skill is a standalone Skill family for AI short-drama and AI comic-drama production.

It turns a story idea into a staged production workflow:

1. Write an executable script.
2. Audit continuity and production risk.
3. Build character cards.
4. Audit character consistency.
5. Build scene cards.
6. Audit scene consistency.
7. Create keyframe and motion prompts.
8. Configure Seedance or another video model.
9. Audit generated video results.
10. Edit, color, troubleshoot, and archive final assets.

The main entry Skill is `ai_manju`. Specialized subskills handle script, character, scene, Seedance, editing, and audit work.

## Skills

| Skill | Purpose |
| --- | --- |
| `ai_manju` | Orchestrates the full AI short-drama workflow. |
| `ai_manju_script` | Turns a story idea into script, scene breakdown, or shot list. |
| `ai_manju_script_auditor` | Audits scripts for continuity drift, invented events, and character replacement. |
| `ai_manju_character` | Designs reusable character assets and character cards. |
| `ai_manju_character_auditor` | Audits character consistency across images and videos. |
| `ai_manju_scene` | Designs reusable scene assets, locations, lighting, and atmosphere. |
| `ai_manju_scene_auditor` | Audits spatial and environment consistency. |
| `ai_manju_seedance` | Handles Seedance 2.0 prompts, camera motion, audio consistency, and Veo comparison. |
| `ai_manju_seedance_auditor` | Audits Seedance prompts, model choice, motion instructions, and outputs. |
| `ai_manju_editing` | Turns generated shots into finished sequences through editing, color, camera, and fixes. |
| `ai_manju_editing_auditor` | Audits edited sequences, transitions, color, audio balance, and export readiness. |
| `ai_manju_asset_auditor` | Checks file versions, naming, delivery readiness, and asset archive quality. |

## Installation

Clone this repository into a Skills directory supported by your agent environment.

For Claude Code project-local installation:

```bash
mkdir -p .claude/skills
git clone <this-repo-url> .claude/skills/ai-manju-skill
```

For Claude Code global installation:

```bash
mkdir -p ~/.claude/skills
git clone <this-repo-url> ~/.claude/skills/ai-manju-skill
```

If your environment expects each Skill as a direct child of the Skills directory, copy or symlink the `ai_manju*` directories from this repository into that directory.

## Usage

Use `ai_manju` when you need the whole workflow or are not sure which specialist Skill to use.

Use specialist Skills directly when the stage is clear:

- Use `ai_manju_script` for story-to-script work.
- Use `ai_manju_script_auditor` before producing assets from a script.
- Use `ai_manju_character` and `ai_manju_character_auditor` for role consistency.
- Use `ai_manju_scene` and `ai_manju_scene_auditor` for environment consistency.
- Use `ai_manju_seedance` and `ai_manju_seedance_auditor` for Seedance-specific prompts and output checks.
- Use `ai_manju_editing` and `ai_manju_editing_auditor` for post-production.
- Use `ai_manju_asset_auditor` before delivery.

## Repository Layout

```text
ai-manju-skill/
├── ai_manju/
│   ├── SKILL.md
│   └── knowledge/
├── ai_manju_script/
├── ai_manju_script_auditor/
├── ai_manju_character/
├── ai_manju_character_auditor/
├── ai_manju_scene/
├── ai_manju_scene_auditor/
├── ai_manju_seedance/
├── ai_manju_seedance_auditor/
├── ai_manju_editing/
├── ai_manju_editing_auditor/
└── ai_manju_asset_auditor/
```

The subskills intentionally remain as sibling directories. Their relative links point to shared knowledge under `ai_manju/knowledge`.

## Knowledge Base

Start with:

- `ai_manju/knowledge/index.md`
- `ai_manju/knowledge/ai_drama_flowchart.md`
- `ai_manju/knowledge/ai_drama_skill_matrix.md`
- `ai_manju/knowledge/cheatsheet.md`
- `ai_manju/knowledge/demo.md`

Seedance-specific references live in `ai_manju/knowledge/seedance2_*.md`.

## License

MIT. See `LICENSE`.
