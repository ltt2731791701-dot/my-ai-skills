# My AI Skills

A curated collection of reusable AI agent skills. Each imported skill is kept in its own directory, with its source attribution and supporting text resources.

## Skills

| Skill | Purpose | Source |
|---|---|---|
| Computer Use | Cross-platform desktop interaction and GUI automation guidance. | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent/tree/main/skills/autonomous-ai-agents/computer-use) |
| Video Remake (ChatCut) | Guidance for recreating videos while preserving motion, framing, timing, and audio. | [ChatCut-Inc/agent-plugin](https://github.com/ChatCut-Inc/agent-plugin/tree/main/codex/skills/video-remake) |
| AnySearch | Real-time web search, vertical search, batch search, and URL extraction using its bundled CLI. | [anysearch-ai/anysearch-skill](https://github.com/anysearch-ai/anysearch-skill) |
| Cangjie Skill | Method for distilling long-form content into reusable, executable skills. | [kangarooking/cangjie-skill](https://github.com/kangarooking/cangjie-skill) |

## Directory layout

- `skills/computer-use/`
- `skills/video-remake/`
- `skills/anysearch/`
- `skills/cangjie-skill/`

## Import and safety notes

- Source skill instructions and selected supporting text files are retained in their original relative layout beneath each skill directory.
- Repository-wide build outputs, unrelated website material, benchmark datasets, personal QR-code images, and local credentials are not imported.
- No source scripts were executed as part of this import. Review scripts and dependencies before running them.
- AnySearch documents optional API-key configuration. Do not commit real API keys, `.env` files, passwords, tokens, or other secrets.
- Refer to each source repository's license and notices before redistributing or using the materials.
