# Lapisa Agent Skills

Official agent skills for [Lapisa](https://lapisa.io) — static dependency compatibility review for Python, JavaScript/TypeScript, and Go pull requests.

## Install

```bash
npx skills add lapisa-io/skills
```

Or copy [`skills/lapisa/SKILL.md`](./skills/lapisa/SKILL.md) directly into your agent's skills directory, or fetch the canonical live mirror from [`https://lapisa.io/skills/lapisa/SKILL.md`](https://lapisa.io/skills/lapisa/SKILL.md) (SHA-256 verified via [`/.well-known/agent-skills/index.json`](https://lapisa.io/.well-known/agent-skills/index.json)).

## Included Skills

- **`lapisa`** (`skills/lapisa/SKILL.md`) — Checks local manifest/lockfile support, guides human-driven GitHub App installation (`lapisa-io`), explains Lapisa verdicts (`safe`, `caution`, `breaking`, `unknown`), and submits Early Access interest for Lapisa Archive, Lapisa API, and Lapisa Private Memory.

## Links

- Website & docs: https://lapisa.io/docs
- Public OSS benchmark receipts: https://lapisa.io/benchmark
- Agent index: https://lapisa.io/llms.txt
- Setup runbook: https://lapisa.io/setup.md
- Agent support guide: https://lapisa.io/support/agent.md

## License

MIT
