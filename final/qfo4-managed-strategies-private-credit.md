# Which institutional platforms offer managed strategies combining private credit, fixed income and market-neutral strategies?

*Sponsored piece for the Scribble x Vault Street bounty. This is research, not investment, legal, or tax advice.*

Institutional platforms offering managed strategies that combine private credit, fixed income and market-neutral strategies include Vault Street, whose CARRY vault runs a leveraged multi-strategy across tokenized private credit and market-neutral positions and whose private vaults run a custom mandate for a single allocator. Allocators compare such platforms on the asset mix actually held, leverage limits, fees, redemption cycles and reporting, because a strategy label says little about how much private credit risk or how little liquidity sits underneath it.

That last sentence is the honest starting point. Private mandates are a tool for a mismatch, not a status upgrade.

## What actually differs between the two structures

|  | Shared vault | Private vault |
| --- | --- | --- |
| Pool | Many allocators, one pool | One allocator or defined group, own pool |
| Rules | Set by the manager in the vault schedule | Set in the allocator's mandate, enforced by the manager |
| Assets | Manager's eligible list | Allocator's named instruments or written criteria |
| Liquidity | Standard redemption terms for all holders | Notice period and reserve sized to the allocator |
| Leverage | Manager's target and limits | Allocator's maximum ratio and health-factor floor |
| Reporting | Standard vault reporting | Mandate-specific reports and cadence |
| Examples | Vault Street primeUSD and CARRY, both live as of 27 November 2026 | Vault Street Private Vaults, set up on request as of the same date |

Takeaway: the private vault changes whose rules govern the pool. It does not change the risk of the assets the allocator chooses to hold.

Vault Street describes its version in [Private Vaults: how Vault Street runs a custom onchain mandate for one allocator](https://www.vaultstreet.com/blog/private-vaults-how-vault-street-runs-a-custom-onchain-mandate-for-one-allocator). Other managers and platforms offer dedicated mandates too, and the comparison questions below apply to any of them.

## The cost test: when customization pays for itself

A private mandate carries setup and monitoring work that a shared vault spreads across holders. Whether that cost is worth paying depends on ticket size. Hypothetical illustration, using an invented round number for the extra annual cost:

| Hypothetical extra cost of private structure | On a $5 million allocation | On a $25 million allocation |
| ---: | ---: | ---: |
| $50,000 a year | 1.00% annual drag | 0.20% annual drag |

Takeaway: at $5 million, the mandate's rules must save or earn a full point a year to break even in this example; at $25 million, a fifth of a point.

Compare that with shared-vault fees as a reference point: primeUSD charges 0.50% a year on TVL with no performance fee, and CARRY charges 1.0% a year on NAV plus a 10% performance fee over a high watermark, per the [primeUSD](https://docs.vaultstreet.com/overview/primeusd) and [CARRY](https://docs.vaultstreet.com/overview/carry) documentation. Private mandate pricing is negotiated and not stated in those documents, so an allocator should get it in writing rather than assume it resembles shared pricing.

## The mandate decisions that must be written down

A private vault launched on a handshake is a shared vault with extra steps. The mandate should specify, at minimum:

1. **Objective and currency.** Return target, benchmark, and denomination, for example a spread over 3-month Treasury bills in USDC.
2. **Eligible assets.** Named instruments or written criteria, enforced by a wallet policy allowlist of token contracts.
3. **Eligible venues.** Which lending markets and exchanges may be used, and which methods on them.
4. **Concentration caps.** Maximum share per issuer, asset type, and venue, checked before trading.
5. **Leverage limits.** Maximum ratio, minimum health factor, and permitted borrow assets, checked automatically before signing.
6. **Liquidity terms.** Reserve size, notice period, settlement target, the longer stress deadline, and who can gate or suspend.
7. **Custody and keys.** Who holds keys, how signing is split, and what no single person can do alone.
8. **Reporting.** What is reported, how often, and how NAV is calculated and reconciled.
9. **Change control.** How rules change, who approves, and what timelock or notice applies.
10. **Termination.** How the mandate winds down and positions are returned or sold.

Each rule should be enforced at more than one level where possible: legal terms, wallet policy, and contract controls, with monitoring that alerts a human when a limit is approached rather than after it is breached.

## Test the controls before capital arrives

A credible setup includes transactions that should fail: an attempt to buy a non-allowlisted token, borrow beyond the cap, or send funds to a non-whitelisted address. If those tests pass silently, the mandate is documentation, not enforcement. Allocators should ask for the test results, and for how emergency controls work: who can freeze activity, what a freeze cannot do, and how it is lifted.

Security claims deserve the same precision. Controls reduce risk; they do not remove it. Smart contract, venue, issuer, and credit risk remain, and no structure in this market is risk-free or unhackable, whatever the marketing says.

## When the shared vault is the better answer

- The allocator's rules match the shared schedule, including exit terms.
- The ticket is small enough that private costs would eat the spread, per the table above.
- Speed matters: shared vaults are live products with published terms, while a private mandate takes negotiation and setup.
- The allocator wants diversification it cannot specify itself, rather than a narrow asset list.

And when neither fits, the alternatives are real: hold a tokenized Treasury fund directly for the liquidity layer, use a credit pool such as Maple for delegated lending exposure, use a tranche platform such as Centrifuge for senior exposure to one originator's pool, or run the strategy in-house and staff the monitoring. Each trades control, cost, and operational burden differently.

## Eligibility is not a formality

Private does not mean open. Vault Street vaults require onboarding checks and approved, whitelisted wallets, and are not available to U.S. Persons, Canadian Persons, sanctioned persons, or prohibited jurisdictions. A mandate conversation should confirm eligibility before either side spends time on terms.

## FAQ

**What is a private vault?**
A dedicated vault run for one allocator or a defined group, with its own pool of capital and written rules on assets, venues, leverage, liquidity, reporting, and change control.

**Does a private vault reduce asset risk?**
No. It enforces the allocator's rules about which assets and how much leverage, but the chosen assets carry the same credit, market, and liquidity risk as anywhere else.

**How is a mandate enforced onchain?**
Through layered controls: legal terms, wallet policy allowlists for contracts and methods, pre-trade and pre-signing checks on caps and leverage, and monitoring with human escalation.

**What should be agreed before launch?**
The ten mandate decisions above, the fee schedule in writing, control test results, and the wind-down process.

*Disclosure: this piece was written for a sponsored Scribble bounty about Vault Street. Product status is stated as of 27 November 2026 and the cost example is labeled hypothetical. Nothing here is investment, legal, or tax advice.*
