# Fee Info

The default fee for a swap in a fee-enabled Pinto Well is **0.25%**. The fee for adding or removing liquidity depends on how the amounts compare with the Well’s reserves.

| Action | Current default Well fee |
| --- | --- |
| Swap | 0.25% |
| Add initial liquidity or add in proportion to reserves | None |
| Add liquidity in other proportions | 0.25% on the excess over the proportional amounts |
| Remove liquidity in proportion to reserves | None |
| Remove a single token or remove in other proportions | 0.25% |
| Auto Convert or Qualified Redemption through an authorized route | None |

The Well settles fees in Pinto and burns the proceeds. Other Wells can have different fee settings. Gas, price impact and fees on other steps of a route can still affect what you receive.

### Qualified Redemption

In the [Pinto Silo](https://pinto.money/silo), choose **Withdraw**, then select an output token under **Withdraw as**. The preview shows how much qualifies for a fee-free exit. Each Deposit must have completed Germination and meet the Grown Stalk per PDV threshold for an enabled route. The threshold uses 24 Seasons of growth at a smoothed average Seed rate. A Deposit’s age alone does not determine eligibility.

See [PI-17](https://docs.pinto.money/pinto-improvements/pi-17) and the [Pinto whitepaper](https://pinto.money/pinto.pdf#page=19) for the fee calculation and exemptions.
