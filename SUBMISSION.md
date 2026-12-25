# DoraHacks submission — paste-ready (Stellar Hacks: Full Orbit)

## Project name
OrbitGuard — The Firewall for AI-Agent Payments on Stellar

## One-liner / tagline
Your AI agent never holds the key. It submits payment intents; OrbitGuard checks them against
policy and signs on Stellar only if every check passes. A prompt-injected agent hits a wall, not your wallet.

## Description (paste into project description)
AI agents are starting to spend money — API credits, data, compute, other agents' services.
But an agent holding a signing key is one prompt injection or runaway loop away from draining
the wallet. OrbitGuard is a policy firewall between the agent and Stellar:

- The agent NEVER holds the secret key. Its only interface is submitting a payment intent
  (destination, amount, memo) via API/CLI.
- OrbitGuard evaluates 8 checks before signing: emergency kill switch, exact stroop amount
  validation, destination validity, fail-closed allowlist (empty = nothing can be paid),
  per-transaction cap, rolling-24h cap, velocity limit against runaway loops, and a mandatory
  memo — every payment must state its reason, recorded on-chain.
- Denied intents are never signed; there is no transaction to regret. Every intent, allowed or
  denied, lands in an append-only audit log whose sha256 can be anchored on-chain via a
  memo-hash transaction, so history can't be quietly rewritten.
- Stellar is the right rail: sub-cent fees and ~5s finality make guarded micropayments viable,
  and text memos carry the agent's stated reason.

Live on Stellar testnet with real transactions (see below). Web UI includes attack presets —
click "Injection: drain to stranger" and watch it get denied before any signature exists.
10 unit tests cover the policy engine including boundary and rolling-window cases.

Market: every team deploying autonomous agents that pay for APIs/services needs spend guardrails;
OrbitGuard is safety-as-a-service middleware for the agent economy. Roadmap: Soroban policy
contract, per-agent budgets, USDC support, human approval queue, denied-intent alerting.

## Tech stack
Node.js, @stellar/stellar-sdk, Horizon testnet API, Friendbot, zero-dependency HTTP server,
vanilla JS UI. Built during the hackathon window (Dec 14–29, 2026).

## Links to fill in
- GitHub repo: <PUBLIC_REPO_URL — parent to create/push, then paste>
- Demo video: docs/demo.mp4 in repo (upload to DoraHacks/YouTube if field requires URL)
- Screenshot: docs/screenshot.png in repo

## On-chain proof (Stellar testnet)
- Agent account: GC7ZZUE2DQNGYF7BVSTMPXYTPQ4HPGPVDC6XX4NVHIEQS7IMD7UKEG4P
  https://stellar.expert/explorer/testnet/account/GC7ZZUE2DQNGYF7BVSTMPXYTPQ4HPGPVDC6XX4NVHIEQS7IMD7UKEG4P
- Friendbot funding tx: 83104b865383ce268c3a8f1ee133dbea45fd7e0027815e5e8fe3e1c4f686f4dd
- Allowed payment 1.5 XLM memo "api credits topup": 5d8499e8f6eefb621e11ed0e3b136659f3673e42413438e7c0ec561d01ebcd53
- Allowed payment (demo video): b8fa3b8f5c1872213b297456974764b53058355d8a7959b9d016149cab3f4040
- Audit-hash anchor tx: 967a87bf60235b919d37328d421fc431c5fadf2d3091c62a72e04c285b3f860b
- Denied intents (non-allowlisted drain, over-cap) intentionally have no tx — never signed.

## How to run (paste into run instructions)
npm install && npm test && node cli.js setup && npm start → http://localhost:4173
CLI: node cli.js pay <destination> 1.5 "api credits topup" (exit 0 allowed / 2 denied);
node cli.js kill on|off; node cli.js anchor; node cli.js audit.
Testnet keys are generated locally to .secrets/ (gitignored); no real funds involved.
