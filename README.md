# distinctive-frontend-design

A Claude Code / Codex skill for building distinctive, production-grade frontend
interfaces — bold, intentional aesthetics with the engineering kept correct
underneath. Exists to kill the generic-AI-frontend attractor: the centered
hero, the lone sans-serif, the purple gradient on white.

**Version 1.0.0 · MIT**

## What it does

- **The gate** — classifies the target first (deployable project vs one-off
  artifact) so posters don't get build pipelines and real sites don't skip
  accessibility.
- **Commitment ritual** — tone, type pairing, color, and the one memorable
  element are declared *before* any code, defeating mean-regression.
- **Rules with teeth** — numbers and named prohibitions instead of soft
  adjectives: weight jumps ≥400, size jumps ≥3x, named slop attractors to
  refuse, a single divergence self-check instead of a compliance list.
- **Engineering standards** — Astro 6 + React islands + strict TypeScript +
  Cloudflare, with explicit hydration directives and a WCAG 2.1 AA gate.

## Built with this skill

- [stele.mazzeleczzare.com](https://stele.mazzeleczzare.com) — landing page
- [A published tessera record](https://mazzeleczzare.com/artifacts/tessera-claude-anchor.html)
- Work across [mazzeleczzare.com](https://mazzeleczzare.com)

## Install

**Claude Code** — clone and symlink into your skills directory:

```bash
git clone https://github.com/mazze93/distinctive-frontend-design
ln -s "$(pwd)/distinctive-frontend-design" ~/.claude/skills/distinctive-frontend-design
```

**Codex** — same pattern into `~/.codex/skills/`.

The skill triggers on frontend work: components, pages, artifacts, posters,
and Astro/React/TypeScript sites targeting Cloudflare.

## License

[MIT](LICENSE)
