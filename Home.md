# 2026 Prop Firm Rule Glossary, Drawdown Mechanics & US Futures vs CFD Guide

Welcome to the official documentation wiki for **[Open Prop Firm Rules Dataset](https://github.com/norkushorrigan105-star/open-prop-firm-rules-dataset)**, maintained by **[PropFirmDex Research Lab](https://www.propfirmdex.com/)**.

This reference guide standardizes the core contract terms audited across **44 live prop trading firms** (expanding toward 100+ firms via rolling audits).

---

## 1. Drawdown Architecture Glossary

| Mechanism | Count in Dataset | Rule Behavior |
| :--- | :---: | :--- |
| **Static Balance Drawdown (`STATIC`)** | 32 | Breach floor never trails upward with floating or closed profits. |
| **End-of-Day Trailing (`TRAILING_EOD`)** | 11 | Floor updates once daily after market settlement based on closed balance high-water mark. |
| **Intraday Unrealized Trailing (`TRAILING_INTRADAY`)** | 1 | Floor trails peak open equity tick-by-tick during live positions. |

Use our interactive calculators before selecting an evaluation:
- [Static vs Trailing Drawdown Calculator](https://www.propfirmdex.com/tools/drawdown-calculator/)
- [Consistency Rule Compliance Calculator](https://www.propfirmdex.com/tools/consistency-calculator/)
- [Lot & Position Size Calculator (Gold / Indices / FX)](https://www.propfirmdex.com/tools/position-size-calculator/)

---

## 2. CFD / FX vs CME Futures Prop Firms

### Top Audited CME Futures & Hybrid Prop Firms (14 in dataset)
- **[FundedNext](https://www.propfirmdex.com/firms/fundednext/)** — STATIC, 10% max loss, 5d first payout (Entry from $32)
- **[E8 Markets](https://www.propfirmdex.com/firms/e8-markets/)** — STATIC, 8% max loss, 8d first payout (Entry from $45)
- **[FXIFY](https://www.propfirmdex.com/firms/fxify/)** — STATIC, 10% max loss, 1d first payout (Entry from $39)
- **[AquaFunded](https://www.propfirmdex.com/firms/aquafunded/)** — STATIC, 8% max loss, 7d first payout (Entry from $38)
- **[Topstep](https://www.propfirmdex.com/firms/topstep/)** — TRAILING EOD, 4% max loss, 5d first payout (Entry from $49)
- **[Apex Trader Funding](https://www.propfirmdex.com/firms/apex-trader-funding/)** — TRAILING INTRADAY, 6% max loss, 8d first payout (Entry from $34)
- **[My Funded Futures](https://www.propfirmdex.com/firms/my-funded-futures/)** — TRAILING EOD, 4.5% max loss, 5d first payout (Entry from $77)
- **[Take Profit Trader](https://www.propfirmdex.com/firms/take-profit-trader/)** — TRAILING EOD, 6% max loss, 1d first payout (Entry from $90)

👉 Explore the full Futures ranking: [Best US Futures Prop Firms (2026)](https://www.propfirmdex.com/rankings/best-futures-prop-firms/)

### Top Audited CFD / FX Prop Firms (30 in dataset)
- **[FTMO](https://www.propfirmdex.com/firms/ftmo/)** — STATIC, 5% daily / 10% max loss, 90% max split
- **[The5ers](https://www.propfirmdex.com/firms/the5ers/)** — STATIC, 5% daily / 10% max loss, 100% max split
- **[FundingPips](https://www.propfirmdex.com/firms/fundingpips/)** — STATIC, 5% daily / 10% max loss, 100% max split
- **[Alpha Capital Group](https://www.propfirmdex.com/firms/alpha-capital-group/)** — STATIC, 5% daily / 10% max loss, 80% max split
- **[Blueberry Funded](https://www.propfirmdex.com/firms/blueberry-funded/)** — STATIC, 5% daily / 10% max loss, 90% max split
- **[IC Funded](https://www.propfirmdex.com/firms/ic-funded/)** — STATIC, 5% daily / 10% max loss, 80% max split
- **[Maven Trading](https://www.propfirmdex.com/firms/maven-trading/)** — STATIC, 4% daily / 8% max loss, 80% max split
- **[BrightFunded](https://www.propfirmdex.com/firms/brightfunded/)** — STATIC, 5% daily / 10% max loss, 100% max split

👉 Explore the full CFD ranking: [Best CFD & Forex Prop Firms (2026)](https://www.propfirmdex.com/rankings/best-cfd-prop-firms/)

---

## 3. Common Payout Pitfalls & Phishing Protection

1. **Consistency Rule Caps**: Many programs enforce a 30%–40% single-day profit ceiling on funded accounts; exceeding it delays withdrawal eligibility until additional balanced sessions are logged.
2. **Clone / Phishing Domain Traps**: Always verify checkout domains against verified official portals using the [PropFirmDex Domain Authenticity Guard](https://www.propfirmdex.com/tools/domain-checker/).
3. **Community Audits & Verified Discounts**:
   - Real Trader Pitfalls & Payout Reports: [https://www.propfirmdex.com/pitfalls/](https://www.propfirmdex.com/pitfalls/)
   - Verified Evaluation Promo Codes: [https://www.propfirmdex.com/promo-codes/](https://www.propfirmdex.com/promo-codes/)
   - Interactive GitHub Pages Benchmark: [https://norkushorrigan105-star.github.io/open-prop-firm-rules-dataset/](https://norkushorrigan105-star.github.io/open-prop-firm-rules-dataset/)