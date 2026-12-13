> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

# Kagent

### An A-share review agent that won't wait for your question

**Reads the clock itself · Watches the data itself · Pulls up yesterday's calls and reconciles them**

[![Python](https://img.shields.io/badge/python-3.11%2B-blue)]()
[![React](https://img.shields.io/badge/React-18-61dafb)]()
[![License](https://img.shields.io/badge/usage-仅供学习-orange)]()

</div>

> For learning and research only. No broker connection, not investment advice.

## Why an Agent

Most AI products are still "a better search box": if you don't ask, nothing happens.

But the rhythm of a trading day waits for no one. The call auction opens at 9:15, and a mainline that held up yesterday can be smashed through by premium selling ten minutes later; at 10:47 the market suddenly rotates mid-session, and every minute of hesitation makes it costlier to deal with; 14:30, the closing window, is the last chance of the day to decide whether to stay or go.

**Kagent doesn't wait for you to speak.** Every trading day, it walks a full lap along the trading clock:

`pre-market attribution → auction validation → first 30 minutes → intraday monitoring → closing window → close review → three-tier playbook`

| | Conversational Agent | Kagent |
|---|---|---|
| **Who initiates** | The question you ask | **Time and data** |
| **When it reacts** | After you speak | **Switches workspaces on schedule; alerts only when a line is crossed** |
| **What it said yesterday** | Stays in the chat log | **Reconciled against validation points the next day** |
| **When you're not looking** | Does nothing | **Keeps computing, closes out the day's books** |

It puts "reliable" ahead of "chatty": **the rule engine handles structural judgment, risk control, and position sizing; the LLM is only responsible for stating the conclusions clearly**. It works with no model connected at all — it falls back to rule-based templates automatically, and the workbench keeps running.

## What it can do

- **Changes workspaces on schedule.** Pre-market, it reviews yesterday and checks the plan; at the auction it validates gap-ups and premiums; intraday it watches positions and the mainline; in the closing window it handles positions; at the close it reviews the day, then lays out tomorrow's playbook after hours.
- **Makes conditional calls.** No "might go up" language. Every judgment carries a confidence level, the next validation point, the conditions that would falsify it, and the opposing case.
- **Watches the stocks you hold.** Continuous intraday scanning, with alerts only when a stop is touched or a threshold is crossed; opportunities that weren't written into the script beforehand don't get chased.
- **Squares the books at the close.** Uses the auction, the first 30 minutes, and intraday results to test yesterday's calls, writing "accepted / falsified" back onto each judgment; the review report keeps the evidence and any execution gaps.
- **Look anything up, anytime.** Market-wide search (A-shares + ETFs), per-stock quotes / intraday / chip distribution / range scans, evidence chains, historical memory, and discussion across different agent roles.
- **Try strategies in a paper account.** Simulate buys, half-exits, and stop-losses against the day's script, recording fills, closed positions, and attribution lessons — all simulated, no real executions.

## Interface

> Real market data and actual interface screenshots (1920×1080). The visual language is **Night Ledger / 夜航复盘账簿**; see [`DESIGN.md`](DESIGN.md) for details.

| Time-slot workbench: the report switches with the phase | Overall judgment: hover for full text, metrics, and falsification |
|---|---|
| ![Workbench](docs/ui-shots/readme-board.png) | ![Overall judgment hover](docs/ui-shots/readme-judge.png) |
| **Evidence chain: every conclusion traces back to the raw input** | **Single stock: quotes, intraday, chips, and auction** |
| ![Evidence chain](docs/ui-shots/readme-evidence.png) | ![Single stock](docs/ui-shots/readme-stock.png) |
| **Range scan: the full distribution, by rule** | **Intraday analysis: multi-timeframe, historical days, rule annotations** |
| ![Range scan](docs/ui-shots/readme-ivscan.png) | ![Intraday analysis](docs/ui-shots/readme-ivchart.png) |

## Up and running in 60 seconds

Windows:

```powershell
.\start.ps1
```

The script brings up the frontend and backend and opens http://localhost:5173; stop it with `.\stop.ps1`. Requires **Python ≥ 3.11** and **Node ≥ 18**.

Manual start:

```bash
pip install -e .
python run_backend.py 8000
cd frontend && npm install && npm run dev
```

**Zero config by default**: the full flow works without an LLM connected. To swap in your own model, press `Ctrl+,` in the interface to open "模型接入" (Model Access).

## Boundaries

- **No broker connection, no orders on your behalf.** It gives judgments, playbooks, alerts, and risk vetoes; whether to act, and how much to buy, is up to you.
- **Not a guaranteed-profit system.** The rule backtest's net expectancy is currently negative; these rules have not been proven to make money.
- **No offline push.** Alerts only show up in the page; if you don't open the page, you didn't get them.
- **Confidence is not probability.** It's just a rule-formula score; there are still very few verifiable samples, not enough to talk about win rates.
- **The paper account lives only in the current process.** Restarting the backend clears simulated positions and fills.
- **Incomplete data is stated plainly.** Better to show "unavailable" than to prop things up with stale data.

## Further reading

- Documentation map (start here): [`docs/INDEX.md`](docs/INDEX.md)
- Frontend and startup: [`frontend/README.md`](frontend/README.md)
- Design and product boundaries: [`DESIGN.md`](DESIGN.md) · [`PRODUCT.md`](PRODUCT.md)
- Minute-review middleware: [`docs/MINUTE_REVIEW.md`](docs/MINUTE_REVIEW.md)
- Testing procedures: [`docs/TESTING.md`](docs/TESTING.md)
- Desktop app

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
