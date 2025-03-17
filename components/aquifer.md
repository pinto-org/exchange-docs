# Aquifer

{% hint style="info" %}
This page is borrowed from the [Basin docs](https://docs.basin.exchange/components/aquifer).\
\
See [IAquifer.sol](https://github.com/pinto-org/exchange/blob/master/src/interfaces/IAquifer.sol).
{% endhint %}

Aquifer is an instance of a Well factory (i.e., a permissionless Well deployer and registry). Aquifer deploys Wells by cloning a pre-deployed Well and stores a mapping of the new Well address to the Well Implementation address.

Aquifer creates the first layer of trust for Pinto Exchange users by providing a way to verify a Well's Implementation given its address. However, users must still verify the authenticity of the Well's Well Function, Pumps and Well Implementation.

***

{% hint style="info" %}
[Aqueduct](https://pinto.exchange/pinto-exchange.pdf#subsection.3.5) is a whitelist of Well Functions, Pumps, Well Implementations and Aquifers. Aqueducts create a single point of trust for users of Pinto Exchange components. As long as all the components of a Well are included in a trusted Aqueduct, the Well can be trusted. In practice, protocols can deploy an Aqueduct that specifies all the Pinto Exchange components liquidity providers can (or must) use in order to receive some form of credit from them. A template Aqueduct has not yet been implemented.[\
](https://docs.basin.exchange/components/pump)
{% endhint %}
