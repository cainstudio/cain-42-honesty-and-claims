# E42 delta v2: published figures contradict the E42 audit

*analysis_version 2026-10-06-e42-delta-v2 · git_head `1d632b0f` · checked 2026-10-06T21:30Z*

> Internal analytical estimate. Not an appraisal, not a financing valuation, not a guarantee.
> Same repository, same operator. This is NOT independent verification.

## Why this delta exists instead of a new 25-file set
The same audit prompt was run earlier today. Its results are the `E42_*` set, commit `60a9e448`
(20:06Z). Since then, HEAD has gained `97281c0c`, `d4f28378` (Mission 2) and `1d632b0f` (Mission 3).
These commits fix authority and trajectory defects, and per their own commit notes they are not live
until a restart. They add no customer, revenue, patent filing or independent verification, so
**valuations A, B and C are unchanged**:

| Valuation | Low | Base | High |
|---|---:|---:|---:|
| A: technology/IP asset | $130k | $200k | $550k |
| B: company/investor | $0.9M | $2.0M | $6.0M |
| C: strategic acquisition | $1.0M | $3.0M | $11M |

## New finding: the live sites publish figures 6x to 300x above the audit
Fetched live on 2026-10-06 ~21:25Z. The same text is on all 3 domains.

| Page | Published claim | Audit position | Class |
|---|---|---|---|
| `/founder.html` | FIRME AI "worth about $12 million today (range $6M-$20M)" | B base $2.0M (high $6M) | MISLEADING |
| `/founder.html` | founder "net worth ... between $12 million and $39 million" | rests entirely on the $12M figure | MISLEADING |
| `/founder.html` | "forward maximum defensible ... $300 million", "2028 ... $1.13 billion" | roadmap ARR x multiple, with no revenue behind it | UNSUPPORTED as a present value |
| `/founder.html` | "IP portfolio ... about $6 million today, up to about $59 million" | A base $200k; see `E42_RECONCILIATION.md` | MISLEADING |
| `/inventions.html` | "multi-million-dollar corporation", "$12 million", atlas "$24.8M / $59.5M" | no incorporation record found; atlas = candidate breadth before any defensibility test | UNSUPPORTED |
| `/` (homepage) | "$2.4 million" (investor), "$575k" (IP) | close to B / slightly above A | PARTIALLY_SUPPORTED |

All of these figures carry an "internal estimate" label. The site still contradicts itself:
the homepage says ~$2.4M, while `/founder.html` and `/inventions.html` say ~$12M.

**Entity status:** `docs/business/PILOT_PACK.md` still says "incorporate first". The repository
contains no certificate of incorporation. A web search for "FIRME AI" San Francisco returned no
company record, no funding and no press. Result: **NO RELIABLE PUBLIC VALUATION FOUND**. The wording
"corporation" is unsupported until the company is incorporated.

## Why this matters for valuation
A diligence reader checks public statements first. If a pre-revenue, unincorporated, solo-founder
venture publicly states a $12M valuation and a $12M-$39M founder net worth, the reader will treat it
as a **credibility discount, not a premium**. Earlier sessions noted the same exposure as a
securities-misrepresentation risk (`CAIN42_FIRME_AI_ACTUAL_VALUE.md` §5). Removing or relabelling
these figures costs nothing in real value. Keeping them puts at risk the one asset the audit rates
highest: evidence discipline (score 72).

## Recommendation (owner decision; NOT applied by this session)
1. Use one public figure: the homepage's ~$2.4M investor estimate, or none at all.
2. Remove the founder net-worth paragraph.
3. Present $300M and $1.13B only as roadmap targets, never next to "worth ... today".
4. Change "corporation" to "venture" until incorporation is filed.
5. Label the atlas $24.8M/$59.5M "candidate breadth, before prior-art review" (per `E42_RECONCILIATION.md`).

## The final question, answered again at this HEAD
A sophisticated buyer would value the code at about **$200k** (A), and the venture at about
**$2M** pre-money (B, pre-seed). A strategic buyer seeking to accelerate an agent-security roadmap
might pay about **$3M** (C). A 10x increase (to about $20M) requires changes in evidence, not more code:
- paying customers, roughly $0.5M-$1M ARR, or 3+ paid enterprise pilots that convert
- one third-party security audit or independent reproduction of the PBFT/authorization claims
  (0 of 67 claims are independently verified today)
- a clean 72-hour multi-region soak (both soak claims FAILED; the fresh run ends about 2026-10-09)
- filed provisionals (PP-03 first) and an incorporated entity that holds the IP assignment
- a credible answer to Microsoft's Agent Control Specification and MCP Security Gateway
