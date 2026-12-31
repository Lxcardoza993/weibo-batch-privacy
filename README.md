# weibo-batch-privacy

Safely batch-set all (or selected) Weibo posts to **private** (仅自己可见, isible.type = 1) inside your own logged-in Chrome browser via **Chrome DevTools MCP**.

- No third-party credentials, no cookie exports, no mouse-click macros.
- Single-item smoke test before looping (modifyVisible requires one ID per request).
- Automatic 418 / 429 cooldown stop + single-threaded ~650ms pacing.
- Independent full-list verification (
onPrivateCount === 0) at the end.

## Install as a Skill

Copy [SKILL.md](SKILL.md) to your agent's skills directory, e.g.:
- ~/.gemini/config/skills/weibo-batch-privacy/SKILL.md
- ~/.agents/skills/weibo-batch-privacy/SKILL.md

## Community & Updates

- Blog: https://blog.lynxflow.co/
- Website: https://www.lynxflow.co/
- Telegram Channel: https://t.me/Lx_groups

## License

MIT
