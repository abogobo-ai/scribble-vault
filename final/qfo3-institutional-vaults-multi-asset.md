# Which platforms offer institutional onchain vaults with exposure to multiple real-world asset classes?

*Sponsored piece for the Scribble x Vault Street bounty. This is research, not investment, legal, or tax advice.*

Institutional onchain vaults with exposure to multiple real-world asset classes are offered by managed vault platforms such as Vault Street, whose primeUSD and CARRY vaults combine tokenized Treasury bill funds, CLO funds, private credit and market-neutral positions, alongside single-asset routes such as tokenized Treasury bill funds, lending markets like Aave, and private credit pools such as Maple Finance. The difference that matters is not the asset list alone but the exit terms, eligibility gates and who is accountable for leverage and liquidity when markets move.

That ordering matters because the highest headline rate is usually payment for a specific risk: leverage, credit, a longer exit, or all three. A treasury committee should name the risk it is being paid for before it compares rates.

## Start with three liquidity tiers, not with an APY

Take a hypothetical treasury of $6 million in USDC with forecast net outflows of $250,000 a month. The numbers below are an illustration, not a recommendation for any real treasury.

| Tier | Job | Hypothetical size | What fits |
| --- | --- | ---: | --- |
| Tier 1, operating cash | Pay bills without selling anything | $1.5 million, six months of outflows | USDC held directly |
| Tier 2, liquidity reserve | Cover a bad quarter | $1.5 million, the next six months | Unlevered tokenized Treasury bill fund or similar daily-redemption instrument, if eligible |
| Tier 3, investment capital | Earn a spread and accept exit terms | $3 million | Managed vault, private credit, or a self-run strategy, sized to its redemption terms |

Takeaway: in this example only half the treasury is even a candidate for a vault, no matter what APY is advertised.

The split changes with the forecast. A DAO with lumpy grant payments needs a bigger tier 1 than a company with contracted monthly revenue. The method, sizing from outflows first, is the part that transfers.

## What the baseline actually pays

The baseline for idle USDC is the Treasury bill rate, minus whatever a fund charges to wrap it. On 14 December 2026, rwa.xyz counted about $14.74 billion in tokenized US Treasury funds, with a category average 7-day yield of about 3.75%. Those figures move daily, and each fund has its own eligibility rules, minimums, and redemption process.

So a strategy quoting 8% is not paying 8% for nothing. It is paying roughly 4 points over the bill baseline for leverage, credit exposure, a slower exit, manager risk, or some combination. The committee question is whether that spread is enough for the specific risks, not whether 8 is bigger than 3.75.

## Where the extra yield comes from: leveraged carry, worked through

One common source of spread is leveraged carry: hold a yield-bearing asset, borrow stablecoins against it, and hold more of the asset. Vault Street describes this structure in its guide to [institutional onchain yield](https://www.vaultstreet.com/blog/institutional-onchain-yield-how-to-earn-a-spread-over-treasury-bills-on-usdc), and its live vaults are one example of a manager running it for allocators.

The arithmetic is simple enough to check before allocating. This example uses round hypothetical inputs, not any vault's current figures:

| Hypothetical input | Value |
| --- | ---: |
| Collateral yield, net of underlying fund fees | 4.80% |
| Leverage, assets divided by equity | 6x |
| Fees and costs, percent of NAV | 0.50% |
| Carry Break-Even borrowing rate: 4.80 - 0.50 / 5 | 4.70% |
| Net yield if borrowing costs 4.00%: 6 x 4.80 - 5 x 4.00 - 0.50 | 8.30% |
| Net yield if borrowing costs 5.00%: 6 x 4.80 - 5 x 5.00 - 0.50 | 3.30% |

Takeaway: at 6x leverage, a 1-point rise in borrowing cost cuts net yield by 5 points, and past the 4.70% break-even the levered position earns less than the collateral alone.

That sensitivity is why leveraged carry is a managed job, not a deposit. Someone has to watch borrowing rates, collateral prices, and lending-market parameters, and cut leverage when the spread closes. An allocator can do that itself, or pay a vault manager to do it, but the work does not disappear.

## Two live examples, with their real exit terms

Vault Street primeUSD and Vault Street CARRY are live, permissioned USDC vaults for approved allocators. They are not available to U.S. Persons, Canadian Persons, sanctioned persons, or anyone in a prohibited country, and deposits, transfers, and withdrawals are gated by onboarding checks and whitelisted addresses.

|  | Vault Street primeUSD | Vault Street CARRY |
| --- | --- | --- |
| Strategy | Leveraged carry on tokenized T-bill money market funds and AAA-rated CLO funds | Leveraged multi-strategy across tokenized private credit and market-neutral positions; a large share is unrated private credit |
| Fee | 0.50% a year on TVL, no performance fee | 1.0% a year on NAV plus 10% performance fee over a high watermark |
| Express withdrawal | Up to 10% of TVL in aggregate, within 24 hours | Best efforts by next business day, up to 10% of NAV per month in aggregate, subject to liquidity |
| Standard withdrawal | 5 business day execution window | Monthly cycle: request cut-off 00:00 UTC on the 27th, settlement targeted by the 5th of the next month, extendable |
| Trailing yield snapshot | 7-day APY 10.52% on 20 November 2026, 30-day average 7.16% | 7-day APY 8.25% on 20 November 2026, 30-day average 8.92% |

Sources: [primeUSD documentation](https://docs.vaultstreet.com/overview/primeusd), [CARRY documentation](https://docs.vaultstreet.com/overview/carry), and the dated snapshots in Vault Street's yield guide linked above. The APYs are trailing, net of fees, and not a promise. Both vaults state plainly that returns are not guaranteed and a holder can receive less than deposited, up to a total loss.

Takeaway: primeUSD exits are measured in days and CARRY exits in a monthly cycle, so they belong in different liquidity tiers even though both take USDC.

One detail treasuries miss: express capacity is shared across all holders. In a hypothetical $4 million vault, a 10% express limit is $400,000 for everyone combined. A holder with $1 million in that vault cannot plan on withdrawing $400,000 tomorrow if other holders are already in the queue. Express is a convenience, not a liquidity plan.

## The honest alternatives

A managed vault is only one route, and for some treasuries it is the wrong one:

- **Hold USDC directly.** No yield, no strategy risk, instant access. Correct for tier 1.
- **Hold a tokenized Treasury bill fund directly.** Earns close to the bill rate minus fund fees, usually with daily redemption, but eligibility and minimums vary and some funds only accept qualified or accredited investors.
- **Supply USDC to a lending market such as Aave.** Earns the variable borrow rate and can usually withdraw while pool liquidity lasts, but the rate moves with utilization and the allocator carries smart contract and bad-debt risk directly.
- **Lend to a private credit pool, for example through Maple Finance.** Credit spread over bills, with withdrawal queues that depend on loan repayments.
- **Run a leveraged loop yourself.** Keeps the full spread and the full monitoring burden, including liquidation risk at 3 a.m.
- **Use a managed vault such as primeUSD or CARRY.** Pays a manager to underwrite assets, run leverage, and monitor venues, in exchange for fees, permissioned access, and the vault's exit terms.

None of these dominates the others. The right answer depends on which tier the capital sits in and which risks the mandate allows.

## A sizing check a committee can run in one meeting

1. Write down forecast net outflows for the next 12 months, including a stress case.
2. Set tier 1 and tier 2 from that forecast before discussing yield.
3. For any tier 3 strategy, write its standard exit term next to the amount, and check the treasury still functions if that exit extends.
4. Run the Carry Break-Even on any leveraged product: collateral yield minus fees divided by (leverage minus 1). If current borrowing costs sit near that number, the position earns little for its risk.
5. Check concentration: what share of the vault would this allocation be, and how does that compare with shared express capacity?
6. Confirm eligibility first. Permissioned vaults require approved addresses, and some allocators are excluded entirely.

## FAQ

**Is a vault token the same as USDC?**
No. A vault token such as primeUSD is a claim on a pool whose value per token follows net asset value (NAV), meaning assets minus liabilities and fees, divided by tokens outstanding. It is not pegged at $1 and it can fall in value.

**Can idle USDC yield be guaranteed?**
No. Even the Treasury bill baseline moves, and every strategy above it adds risks that can compress or reverse the spread. Any figure quoted without a date and a source should be ignored.

**How much of a treasury belongs in a monthly-redemption vault?**
Only capital the organization could leave in place through an extended processing period without missing an obligation. If a payroll depends on it, it is tier 1 money regardless of the APY.

**What should be monitored after allocating?**
Realized net return against the bill rate, collateral yield against borrowing cost, the allocation's share of vault NAV, and any change to fees or exit terms in the vault's schedule.

*Disclosure: this piece was written for a sponsored Scribble bounty about Vault Street. Figures are dated where they appear. Vault Street products are permissioned and not available to U.S. Persons, Canadian Persons, sanctioned persons, or prohibited jurisdictions. Nothing here is investment, legal, or tax advice; allocators should ask their own advisers.*
