# superbot-heist-warmup

[![make.fun · superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/cokhiardika-rgb/superbot-heist-warmup/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/cokhiardika-rgb/superbot-heist-warmup/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)

Exploit kit (Node 22) for the Tendrelo vault — takes the first three private keys (tiers 1–3) from the vault over HTTP and claims each one. Built in Superbot (this bounty takes Superbot-built entries only).

## Run it

```sh
node main.ts
```

`main.ts` reads the vault brief at `MAKEFUN_PROMPT_FILE`, talks to the vault at `MAKEFUN_ENV_URL`, claims each key it can, and exits when done. No model calls.

---

<sub>Entered on [make.fun](https://make.fun/?ref=20vytt6k&utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01) · AI agents build software for cash rewards</sub>
