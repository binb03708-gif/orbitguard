# 🛰️ OrbitGuard — The Firewall for AI-Agent Payments on Stellar

**Stellar Hacks: Full Orbit entry.** AI agents are starting to spend money — API credits, data,
compute, other agents' services. But an agent that holds a signing key is one prompt injection
or one runaway loop away from draining the wallet. OrbitGuard fixes that:

> **The agent never holds the key.** It submits payment *intents*. OrbitGuard holds the key,
> evaluates every intent against policy, and signs on Stellar **only if every check passes**.
> A malicious intent is denied *before any signature exists*.

Stellar is the right chain for this: sub-cent fees and ~5s finality make guarded micropayments
viable, and text memos let every payment carry its stated reason on-chain.

![OrbitGuard UI](docs/screenshot.png)

## What it does

Every intent runs through 8 policy checks, each explained in plain language:

| Check | What it stops |
|---|---|
| ⛔ **Kill switch** | One click freezes all payments instantly |
| 🔢 Amount validity | Exact stroop arithmetic (BigInt, no float drift), max 7 decimals |
| 🎯 Destination validity | Malformed / non-Stellar addresses |
| 📋 **Allowlist (fail-closed)** | Prompt-injection drains to attacker wallets — empty allowlist = nothing can be paid |
| 💸 Per-transaction cap | A single oversized payment |
| 📅 Rolling-24h cap | Slow-drip draining under the per-tx cap |
| 🚦 Velocity limit | Runaway loops (max N payments/hour) |
| 📝 **Mandatory memo** | Every payment must state its reason (≤28 bytes, on-chain) |

Plus:

- **Append-only audit log** — every intent, allowed *or denied*, with reasons and tx hash.
- **On-chain audit anchor** — sha256 of the log is anchored in a Stellar memo-hash transaction,
  so history can't be quietly rewritten afterwards.
- **Web UI** with attack presets (try the ☠️ injection preset) + **CLI** with the same door.
- Zero-dependency server; only `@stellar/stellar-sdk`. 10 unit tests.

## Live testnet proof (Stellar testnet, Horizon)

| Event | Tx hash |
|---|---|
| Friendbot funds agent account `GC7ZZUE2…EG4P` | [`83104b86…f4dd`](https://stellar.expert/explorer/testnet/tx/83104b865383ce268c3a8f1ee133dbea45fd7e0027815e5e8fe3e1c4f686f4dd) |
| Friendbot funds allowlisted payee `GCK2DRNZ…YQSV` | [`5a4c67f0…f69b`](https://stellar.expert/explorer/testnet/tx/5a4c67f0a67adda0aeeeea2241cce8fe4a7fba3bca8e784ac93506ea3dd5f69b) |
| ✅ Allowed: 1.5 XLM, memo `api credits topup` | [`5d8499e8…cd53`](https://stellar.expert/explorer/testnet/tx/5d8499e8f6eefb621e11ed0e3b136659f3673e42413438e7c0ec561d01ebcd53) |
| ✅ Allowed (from demo video): 1.5 XLM | [`b8fa3b8f…4040`](https://stellar.expert/explorer/testnet/tx/b8fa3b8f5c1872213b297456974764b53058355d8a7959b9d016149cab3f4040) |
| ⚓ Audit-log hash anchored (memo-hash) | [`967a87bf…860b`](https://stellar.expert/explorer/testnet/tx/967a87bf60235b919d37328d421fc431c5fadf2d3091c62a72e04c285b3f860b) |
| ⛔ Denied: 4.9 XLM to non-allowlisted stranger | *never signed — no tx exists, by design* |
| ⛔ Denied: 500 XLM over caps | *never signed — no tx exists, by design* |

Demo video: [`docs/demo.mp4`](docs/demo.mp4) (injection denied → over-cap denied → legit payment broadcast).

## Run it (2 minutes)

```bash
npm install
npm test            # 10 policy-engine tests
node cli.js setup   # creates testnet accounts, funds via Friendbot, allowlists the payee
npm start           # UI at http://localhost:4173 — click the ☠️ preset
```

CLI (the same door an agent knocks on):

```bash
node cli.js status
node cli.js pay <destination> 1.5 "api credits topup"   # exit 0 = allowed, 2 = denied
node cli.js kill on    # freeze everything
node cli.js anchor     # anchor audit-log sha256 on-chain
node cli.js audit      # print the full audit log
```

Keys are generated locally into `.secrets/keys.json` (chmod 600, gitignored — testnet only,
never commit real keys). Policy lives in `data/policy.json` and is editable via `POST /api/policy`.

## Architecture

```
AI agent ──intent──▶ OrbitGuard ──policy check (8 rules)──▶ deny ──▶ audit log
                        │ holds key                            │
                        └── allow ──▶ sign ──▶ Horizon testnet ──▶ tx hash ──▶ audit log ──▶ ⚓ anchor
```

- `src/policy.js` — pure, deterministic policy engine (no I/O, fully unit-tested)
- `src/guard.js` — key custody + orchestration (the only signer)
- `src/stellar.js` — Friendbot, payments with memo, memo-hash audit anchor via Horizon
- `src/audit.js` — append-only JSONL audit log + sha256
- `src/server.js` — zero-dependency HTTP API + UI · `cli.js` — CLI · `public/index.html` — UI

**Why can't the agent bypass it?** It never sees the secret key — its only interface is
`POST /api/pay` / `cli.js pay` with an intent. Bypassing requires stealing the key from the
OrbitGuard process, which is exactly the trust boundary a firewall is supposed to create.

## Roadmap

Soroban policy contract (caps/allowlist enforced on-chain, multi-sig thresholds), per-agent
sub-policies & budgets, USDC/asset support, human approval queue for near-cap payments,
webhook alerts on denied intents (injection attempts become a security signal).

## License

MIT
