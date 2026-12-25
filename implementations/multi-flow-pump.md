# Multi Flow Pump

{% hint style="info" %}
This page is borrowed from the [Basin docs](https://docs.basin.exchange/implementations/multi-flow-pump).\
\
See [MultiFlowPump.sol](https://github.com/pinto-org/exchange/blob/master/src/pumps/MultiFlowPump.sol).
{% endhint %}

Oracles are a core piece of the decentralized financial tech stack. Non-network-native oracles that require additional trust assumptions beyond the integrity of the network are the only current option for EVM-native protocols in a post-Merge environment because current network-native oracles are not resistant to inter-block MEV manipulation.

**Multi Flow** is a multi-block MEV resistant network-native oracle for arbitrary current data in an EVM for both instantaneous and time-weighted values.

### Pumps used by Pinto

The PINTO:USDC, PINTO:cbETH and PINTO:cbBTC Wells apply reserve caps at one-second intervals. [PI-18](https://pinto.money/pi/18/) replaced the Pump for PINTO:USDC. If the new Pump cannot calculate a valid capped update, it keeps the last valid capped reserves. See [Contracts](../resources/contracts.md) for the Pump used by each Well.

Check out the [Multi Flow whitepaper](https://pinto.exchange/multi-flow-pump.pdf) for more information and complete formulas.
