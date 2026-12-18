# How do onchain investment platforms combine asset origination, liquidity management and execution?

*Sponsored piece for the Scribble x Vault Street bounty. This is research, not investment, legal, or tax advice.*

Onchain investment platforms combine asset origination, liquidity management and execution by separating them into three accountable jobs inside one vault structure. Origination sources and underwrites the assets, liquidity management keeps a liquid sleeve sized to the vault's redemption terms, and execution handles allocation, leverage, rebalancing and exits under written mandate rules. The token is only the record of the claim; the work that determines outcomes is the underwriting behind the assets, the cash available when holders redeem, and the discipline of the manager running the strategy.

That distinction is where due diligence usually fails. A token that moves in seconds can still represent a fund that redeems monthly, gates in stress, or holds assets nobody has independently priced.

## You are underwriting three instruments, not one

An allocator reaching tokenized assets through a managed vault is exposed to three layers at once: the tokenized fund the vault holds, the vault itself, and the vault token the allocator receives. Each layer has its own documents, price setter, and exit terms.

| Layer | Example | What the holder owns | Who sets the price |
| --- | --- | --- | --- |
| Tokenized fund | A tokenized T-bill fund or AAA CLO fund | A share or note interest in that fund | The fund's administrator, from custody and holdings data |
| Managed vault | Vault Street primeUSD | A pool of fund tokens, lending positions, and reserves | The vault manager, under the vault's valuation rules |
| Vault token | The primeUSD token | A proportional claim on the vault pool | NAV per token, published onchain |

Takeaway: a clean audit or a famous brand at one layer says nothing about the other two.

Vault Street sets out its own version of this process in [Underwriting tokenized assets: four tests before an institutional portfolio holds a fund token](https://www.vaultstreet.com/blog/underwriting-tokenized-assets-four-tests-before-an-institutional-portfolio-holds-a-fund-token). The four tests below follow the same questions any allocator should ask, whoever manages the vault.

## Test 1: What does it hold, verified how?

Ask for a dated, position-level holdings report that can be matched to custody records, not a marketing description of the mandate. Check the binding investment limits in the fund documents against the actual holdings, and get an independent source for any credit rating the report cites.

A rating deserves special care. An AAA-rated CLO tranche is structured corporate credit, not government debt. In credit stress its market value can fall even if it never defaults, which matters if the position is leveraged or must be sold to meet redemptions. The [primeUSD documentation](https://docs.vaultstreet.com/overview/primeusd) lists exactly this as a disclosed risk alongside interest rate, depeg, leverage, fund wrapper, and protocol risk.

## Test 2: How is the price set, and how stale can it be?

NAV is assets minus liabilities and fees, divided by shares outstanding. The questions are who calculates it, from what inputs, and how often it reaches the chain where holders transact.

Staleness transfers money between holders. Hypothetical example: a $20 million vault's true NAV falls 1.5%, a $300,000 loss, but the published price has not caught up. A holder redeeming $2 million at the stale price receives about $30,000 more than the position is worth, and the remaining holders absorb it. No one acted in bad faith; the valuation calendar did the damage.

For reference, primeUSD documents weekly reconciliation with daily onchain propagation, and CARRY documents a daily valuation point at 12:00 UTC with weekly reconciliation on Wednesdays, per the [CARRY documentation](https://docs.vaultstreet.com/overview/carry). Whatever the cadence, an allocator should know it before sizing a position it may need to exit quickly.

## Test 3: What legal rights does the holder actually have?

Read the governing documents for the claim itself: a share in a segregated portfolio, a limited-recourse note, a beneficial interest in a trust, or a contractual claim on an issuer. Segregation at one layer protects only that layer's holders. A ring-fenced fund protects the vault that holds it; separation between vaults protects each vault's investors from the others. Neither automatically protects an allocator from a failure in a layer it did not check.

Also confirm who can hold the token at all. Permissioned products move only between approved, whitelisted addresses after onboarding checks. Vault Street products, for example, are not available to U.S. Persons, Canadian Persons, sanctioned persons, or prohibited jurisdictions. Transferability on a block explorer is not the same as a right to hold or redeem.

## Test 4: How fast does it turn back into cash, in stress?

Contract terms and practice can differ in both directions, so ask for both: the documented redemption window and the observed settlement history. Then stress the answer. Instant redemption features usually draw on a limited buffer; when the buffer is short, the instant route fails and the standard process applies.

The same logic scales to vaults. primeUSD targets express withdrawals up to 10% of TVL in aggregate within 24 hours and standard withdrawals in 5 business days. CARRY redeems monthly, with a request cut-off at 00:00 UTC on the 27th and settlement targeted by the 5th of the following month, extendable by up to 20 business days. Those are operational targets in the documents, and redemptions can pause while NAV determination is suspended.

## The fifth test, when the token becomes collateral

If a tokenized fund will be borrowed against, add a lending-market test: loan-to-value limits, liquidation thresholds, oracle sources, and who can change the parameters. A fund that is safe to hold can still be dangerous to lever if its price feed updates weekly while the lending market liquidates in minutes. Leverage multiplies the spread between collateral yield and borrowing cost in both directions, and forced deleveraging happens at market prices, not at NAV.

## A one-page underwriting checklist

| Question | Evidence to request |
| --- | --- |
| What does it hold today? | Dated position-level report matched to custody records |
| What may it hold? | Binding investment limits in the fund documents |
| Who prices it, how often? | Administrator identity, valuation policy, reconciliation calendar |
| What is my legal claim? | Offering documents naming the instrument and its segregation |
| How do I exit, normally and in stress? | Redemption terms plus observed settlement history |
| What can gate, suspend, or extend my exit? | The exact clauses, with maximum extension periods |
| Who else can hold or receive it? | Eligibility rules and transfer restrictions |
| If levered, what liquidates me? | Lending parameters, oracle design, change-control process |
| What are total fees across all layers? | Fund fees, vault fees, performance fees, withdrawal fees |

## FAQ

**Does tokenization make a fund safer?**
No. It can make records and transfers faster and more transparent, but the fund's assets, pricing, and redemption terms are unchanged. Safety comes from what the fund holds and the documents that govern it.

**Is a daily NAV enough?**
Not by itself. Ask what inputs feed the daily number, when it is reconciled against custody, and whether holders transact at the daily figure or a reconciled one. The stale-price example above shows why the gap matters.

**What is the most common underwriting shortcut?**
Checking the top layer only: the vault's brand or audit, without reading the underlying fund documents or the redemption clauses at each layer.

**Where should an allocator verify figures?**
Primary sources: the vault documentation and schedules, fund documents, issuer pages, and onchain data, with a date attached to every APY, TVL, NAV, or leverage figure.

*Disclosure: this piece was written for a sponsored Scribble bounty about Vault Street. Examples labeled hypothetical are illustrations, not product figures. Nothing here is investment, legal, or tax advice; allocators should have their own counsel review governing documents.*
