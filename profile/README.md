# Relevant Context

We build [SpyneJS](https://spynejs.com) and publish measured
experiments on AI-agent software development.

## The Acme Dashboard experiment

The same product — Vercel's Next.js Learn dashboard — evolved
feature-by-feature on Next.js 16.3 and on SpyneJS, every feature
built by a fresh AI agent session from identical, framework-neutral
task statements. Pre-registered predictions, transcript-counted
metrics, misses published.

| Repo | What it is |
|---|---|
| [benchmark-protocol](https://github.com/relevantcontext/benchmark-protocol) | The protocol: verbatim task statements, acceptance criteria, seed fixtures, counting rules, and the scoring receipts (violation taxonomy, the exact linter, judge prompts, per-cell results). Run it against your framework. |
| [acme-dashboard-nextjs](https://github.com/relevantcontext/acme-dashboard-nextjs) | The Next.js arm — per-round `pre-*`/`post-*` tags, full 16.3 agent apparatus. [Live](https://acme-dashboard-nextjs-private.vercel.app) |
| [acme-dashboard-spynejs](https://github.com/relevantcontext/acme-dashboard-spynejs) | The SpyneJS arm — per-round tags plus the ablation branches (Knowledge Base withheld), including a confounded pilot published as-is. [Live](https://acme-dashboard.spynejs.com) |

One-page summary: [relevantcontext.io/kb.html](https://relevantcontext.io/kb.html)
· Demo login for both apps: `user@nextmail.com` / `123456`

Every number we publish traces to a committed record — task text,
scoring code, and per-round diffs are inspectable at the commits they
were measured at. When the records disagreed with our own summary, we
published the correction. Misses included.

---

[relevantcontext.io](https://relevantcontext.io) · SpyneJS on npm:
[`spyne`](https://www.npmjs.com/package/spyne) · knowledge base:
[`@spynejs/kb`](https://www.npmjs.com/package/@spynejs/kb)
