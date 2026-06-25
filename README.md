# monid-bookwatch-arb

**Bookwatch Arb** — a cross-venue prediction-market arbitrage scout powered by the
[Monid](https://monid.ai) data API. It finds the same real-world question priced differently on
**Polymarket vs Kalshi**, drops illiquid novelty markets, prices both legs, computes net edge
after the official Kalshi fee, and returns a compact ranked table with **trust / thin / suspect**
flags. Read-only / paper — it never places real orders.

## Install

```bash
npx skills add Jasper0122/monid-bookwatch-arb
```

Works with any agent that reads `SKILL.md` (Claude Code, Codex, Cursor, …).

## Setup

```bash
npm install -g @monid-ai/cli
monid keys add -k <your-key> -l main      # key from https://app.monid.ai/access/api-keys
```

Then say **"find arbs"** / **"套利"**.

## How it works

1. Scan server-side matched Polymarket×Kalshi pairs (wide, cheap)
2. Drop junk (esports / single-match sports / reality TV) before paying for prices
3. Price both legs; compute net edge after the verified Kalshi taker fee
4. Auto-flag 🟢 trust / 🟡 thin / 🔴 suspect and rank

Full scan ≈ **$0.065/run**. Read-only research, not financial advice. Real clean arbs are rare —
zero found is the normal, honest result.

See [`skills/bookwatch-arb/SKILL.md`](skills/bookwatch-arb/SKILL.md) for the full pipeline.
