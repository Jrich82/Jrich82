# Jon Rich

**I build Solana systems that are safe with real money and provably fair to the people using them.**

Self-taught builder from Maine. I work mostly in Python and TypeScript, with Rust/Anchor on Solana. I like writing tests first, putting hard limits in code and writing READMEs that tell the truth about what works.

---

## Featured work

### 🚀 [Maineiac Snipe](https://github.com/Jrich82/Maineiac-Snipe): Solana trading bot
A pump.fun scanner and trading bot that **runs in paper mode by default** and treats real funds as a hazard.
- Live trading requires two separate switches. Loss caps per buy, per day and on total exposure cannot be turned off.
- On-chain execution goes `pending → sent → open`. The position is written *before* broadcast, confirmed via `getSignatureStatuses` and filled from actual balance changes. A reconciler finishes anything left in flight.
- A decision journal records every candidate, bought or not, so any entry rule has to beat a measured base rate.
- **313 tests** run in GitHub Actions on every push. A five-agent code review is tracked in the repo, along with its fixes.

`Python` `Solana` `Jupiter` `React`

### 🎲 CyberDice: provably fair casino on Solana
13 games (dice, cards and originals) built on **commit-reveal randomness**. The server seed's hash is published before you bet and revealed after, so any result can be reproduced at `/provably-fair`. The house edge is shown on every game.

`Rust` `Anchor` `Next.js` `TypeScript` · *devnet demo; repo private, walkthrough on request*

### 🎟️ [FairDraw](https://github.com/Jrich82/Fair-Draw): verifiable winner picker
A single offline web page that picks winners and leaves a **receipt anyone can re-run** to prove the draw wasn't rigged. Optional drand beacon entropy is pinned before the round exists. It comes with a byte-level protocol spec and a separate command-line verifier.
- Zero dependencies, no build step, no network calls
- **127 tests**, including NIST vectors and chi-square uniformity checks

`JavaScript` `Cryptography`

### 📈 Sports-market edge lab
Elo and EPA power ratings blended with market prices for Polymarket/Kalshi, judged on **closing-line value** rather than win rate. Walk-forward backtests and every pick are logged *before* results come in. An MLB ensemble model combines six data sources.

`Python` `pandas` `Backtesting`

---

## Also built

- **[Radar-Raider](https://github.com/Jrich82/Radar-Raider)**: hyper-local rainfall totals from free NOAA radar data. It stores one row per location per hour instead of the 24.5M-cell grid. 126 tests, CI. `Python`
- **Hero Forge**: browser character creator with procedural pixel-art sprites, real race/class/skill rules, no build step. Tests render all 56 race × class combinations. `JavaScript` `Canvas`
- **[gh0st.lol](https://gh0st-lol.vercel.app)**: ethical-hacking learning game with a real recon terminal and an AI mentor. `Next.js` `AI`
- **[Spielburg Valley map](https://jrich82.github.io/spielburg-map/)**: interactive, annotated fan map tribute to Quest for Glory I. `Leaflet`

---

## Tools I use

**Languages:** Python · TypeScript/JavaScript · Rust
**Crypto:** Solana · Anchor · web3.js · Jupiter · commit-reveal / provably fair design
**Web:** Next.js · React · Tailwind
**Data & ops:** SQLite · pandas · pytest · GitHub Actions · Vercel · Railway

## Contact

Open to engineering roles in crypto, especially trading infrastructure and Solana development.

- **Email:** [jarjlw1821@gmail.com](mailto:jarjlw1821@gmail.com)
- **Telegram:** [@JonnyRico82](https://t.me/JonnyRico82)
- **X:** [@jon_rich1982](https://x.com/jon_rich1982)
