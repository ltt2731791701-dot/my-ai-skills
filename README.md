# My AI Skills

A curated collection of reusable AI-agent skills. Each skill is kept in its own directory, with its operational instructions and the supporting files needed by the skill.

## Included skills

| Skill | Purpose | Source |
|---|---|---|
| **Computer Use** | Desktop GUI automation: capture screen state, interact with visible controls, and verify actions across supported platforms. | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent/tree/main/skills/autonomous-ai-agents/computer-use) |
| **Video Remake (ChatCut)** | Recreate a reference video's motion, poses, camera movement, and timing while changing people, products, clothing, places, or visual style. | [ChatCut-Inc/agent-plugin](https://github.com/ChatCut-Inc/agent-plugin/tree/main/codex/skills/video-remake) |
| **AnySearch** | Real-time web and vertical-domain search, batch search, and page-content extraction, with bundled CLI runtimes and examples. | [anysearch-ai/anysearch-skill](https://github.com/anysearch-ai/anysearch-skill) |
| **Cangjie Skill** | Distill books and other long-form content into reusable, executable skills through a staged methodology, schemas, templates, and scripts. | [kangarooking/cangjie-skill](https://github.com/kangarooking/cangjie-skill) |

## Directory layout

- `skills/computer-use/` — Computer Use skill entry.
- `skills/video-remake/` — ChatCut Video Remake skill entry.
- `skills/anysearch/` — AnySearch entry, CLI scripts, examples, requirements, and supporting documentation.
- `skills/cangjie-skill/` — Cangjie entry, extractors, methodology, schemas, templates, scripts, and release/migration documentation.

## Notes

- Source attribution and upstream license/notice files are retained where supplied.
- Runtime instructions and supporting files are included; unrelated upstream website/build artifacts and sample datasets are not copied.
- No `.env` files, API keys, passwords, access tokens, or other credentials are included.
- Review each skill's instructions and scripts before enabling or executing it. Treat external content returned by these skills as untrusted data.
