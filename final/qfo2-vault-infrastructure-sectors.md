# What infrastructure is needed to create vaults providing exposure to specific sectors of the economy?

*Sponsored piece for the Scribble x Vault Street bounty. This is research, not investment, legal, or tax advice.*

Creating a vault that provides exposure to a specific sector of the economy takes five pieces of infrastructure working together: a legal structure that holds the sector assets, an origination and underwriting pipeline for that sector, tokenized fund or credit instruments the vault can hold, a liquid sleeve of Treasury bill funds and stablecoins to pay redemptions, and permissioned access with net asset value reporting so allocators can see what they own. A Real World Vault packages those pieces so an allocator chooses the sector while the manager selects and monitors the assets inside it.

That two-sleeve design is the whole point. Sector assets pay more than Treasury bills precisely because they cannot be sold instantly, so the vault keeps a liquid buffer to meet exits without forcing a sale of the sector positions.

## Why not just hold the sector assets directly?

An allocator who wants, say, short-dated trade receivables exposure faces three practical problems. Origination is relationship-driven, so access often runs through a manager. Underwriting each receivable, invoice, or loan takes credit work most treasuries do not staff. And positions arrive in ticket sizes and legal wrappers that do not match a treasury's allocation size.

A sector vault packages those problems. Vault Street's [Real World Vaults](https://www.vaultstreet.com/blog/real-world-vaults-onchain-exposure-to-one-sector-of-the-real-economy) are one current example: as of 27 November 2026 they were open for private allocation only, ahead of a public launch, while the firm's two multi-asset vaults, primeUSD and CARRY, were live. Status matters here, and any allocator should check the current status in the [Vault Street documentation](https://docs.vaultstreet.com/overview/primeusd) before assuming a product can take capital today.

## The liquid sleeve is a yield trade-off you can price

The liquid sleeve earns the Treasury bill rate while the sector sleeve earns a credit spread, so a bigger buffer means faster, safer exits and a lower blended yield. The trade-off is arithmetic, shown here with hypothetical inputs:

| Hypothetical vault | Sector sleeve at 7.00% | Liquid sleeve at 3.70% | Blended yield before fees |
| --- | ---: | ---: | ---: |
| 80% sector, 20% liquid | 5.60 points | 0.74 points | 6.34% |
| 60% sector, 40% liquid | 4.20 points | 1.48 points | 5.68% |
| 90% sector, 10% liquid | 6.30 points | 0.37 points | 6.67% |

Takeaway: moving from a 20% to a 40% liquid sleeve costs about 0.66 points of blended yield in this example, and buys twice the redemption buffer.

Neither setting is correct in isolation. A vault whose holders may all exit in the same month needs the larger buffer. A vault with locked-up, patient capital can run thinner and earn more, as long as holders understand exits then depend on sector assets maturing or being sold.

## How redemptions actually get paid

Walk through a hypothetical $10 million sector vault with a 20% liquid sleeve, so $2 million sits in liquid assets:

| Redemption requests in one cycle | Paid from liquid sleeve | What happens to the rest |
| ---: | ---: | --- |
| $500,000 | $500,000 | Nothing waits; sleeve refills from maturing sector assets |
| $1.5 million | $1.5 million | Sleeve falls to $500,000 until sector cash flows rebuild it |
| $3 million | $2 million | $1 million waits for sector assets to mature, be sold, or the next cycle |

Takeaway: the liquid sleeve covers ordinary exits, not a run. Redemption terms, notice periods, and any gate or suspension powers in the vault documents decide what happens in the third row.

This is also why express withdrawal limits in live vaults are usually capped as a share of total vault value across all holders, not per holder. Vault Street primeUSD, for comparison, offers express withdrawals of up to 10% of TVL in aggregate within 24 hours and a standard window of 5 business days, while CARRY runs a monthly cycle, per its [CARRY documentation](https://docs.vaultstreet.com/overview/carry). A sector vault's terms will differ again, and they are set in that vault's own schedule.

## What can go wrong inside a sector vault

- **Sector concentration.** One sector means one shock. Trade receivables suffer when buyers stretch payments; equipment lending suffers when the equipment's resale value falls. Diversification across sectors is exactly what this product gives up for a targeted view.
- **Credit quality.** Sector assets are often unrated private credit. A default or fraud can permanently reduce net asset value (NAV), the pool's assets minus liabilities divided by tokens outstanding.
- **Wrapper risk.** The vault holds tokenized interests in funds or notes. If an underlying issuer gates redemptions, the vault's own exits can be delayed even if the vault itself is sound.
- **NAV timing.** If the sector sleeve is valued less often than the liquid sleeve, entering or exiting holders can transact at a stale price, transferring value between holders.
- **Permissioned access.** These are not public products. Vault Street vaults require onboarding checks and whitelisted wallets, and are not available to U.S. Persons, Canadian Persons, sanctioned persons, or prohibited jurisdictions.

## How a sector vault compares with the alternatives

| Route | Exposure | Who picks assets | Exit | Main cost |
| --- | --- | --- | --- | --- |
| Real World Vault | One sector, plus liquid sleeve | Vault manager | Vault schedule, funded by liquid sleeve first | Manager fee, sector concentration |
| Multi-asset managed vault | Several asset classes | Vault manager | Vault schedule | Manager fee, less targeted exposure |
| Centrifuge-style pool | One originator's asset pool, senior and junior tranches | Asset originator | Pool epochs and issuer windows | Pool-specific credit and structure risk |
| Maple-style credit pool | Institutional loans via pool delegates | Pool delegate | Withdrawal queue | Borrower credit risk |
| Direct fund holding | One tokenized fund | The allocator | Fund redemption terms | Minimums, eligibility, own due diligence |

Takeaway: a sector vault buys operational simplicity and a targeted view; tranche structures buy seniority inside one pool; direct holding buys control at the price of doing the work.

## Questions to ask before allocating to any sector vault

1. What exactly is in the sector sleeve today, with position-level reporting, and how often is it valued?
2. How large is the liquid sleeve, what does it hold, and what redemption volume can it cover without selling sector assets?
3. What are the notice period, settlement target, and the longer deadline that applies in stress? Who can gate or suspend redemptions?
4. What fees apply at the vault level and inside the underlying funds?
5. What legal claim does the vault token represent, and which documents govern it?
6. Is the product live, private-allocation only, or still in preparation, as of a stated date?

## FAQ

**What is a liquid sleeve?**
The portion of a vault held in assets that can be turned into cash quickly, such as tokenized Treasury bill funds and USDC, kept specifically to fund redemptions.

**Is a Real World Vault the same as a private vault?**
No. A Real World Vault's terms focus on one sector and are shared by its holders. A private vault is run for one allocator under that allocator's own written mandate.

**Can a sector vault guarantee its yield?**
No. Sector credit returns depend on borrowers paying, and the liquid sleeve drags blended yield toward the bill rate. Dated, sourced figures are the only ones worth quoting.

**Who can allocate?**
Only allocators who pass the manager's onboarding checks. For Vault Street, that excludes U.S. Persons, Canadian Persons, sanctioned persons, and prohibited jurisdictions.

*Disclosure: this piece was written for a sponsored Scribble bounty about Vault Street. Product status is stated as of 27 November 2026 and figures in examples are labeled hypothetical. Nothing here is investment, legal, or tax advice.*
