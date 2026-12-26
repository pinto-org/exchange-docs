# Contracts

### Pinto Exchange components

| Contract | Base Address |
| --- | --- |
| Aquifer | [0xBA51AA60B3b8d9A36cc748a62Aa56801060183f8](https://basescan.org/address/0xBA51AA60B3b8d9A36cc748a62Aa56801060183f8) |
| Constant Product 2 Well Function | [0xBA510C289fD067EBbA41335afa11F0591940d6fe](https://basescan.org/address/0xBA510C289fD067EBbA41335afa11F0591940d6fe) |
| Stable 2 Well Function (PINTO:USDC) | [0xdea2f49B2db14C1bC30685529fF09251eF342397](https://basescan.org/address/0xdea2f49B2db14C1bC30685529fF09251eF342397) |
| Original Stable 2 Well Function | [0xBA51055a97b40d7f41f3F64b57469b5D45B67c87](https://basescan.org/address/0xBA51055a97b40d7f41f3F64b57469b5D45B67c87) |
| Stable 2 Lookup Table with A = 1 | [0xBA510A1Eb7262853CdF910dB2f6E4d1EE9457196](https://basescan.org/address/0xBA510A1Eb7262853CdF910dB2f6E4d1EE9457196) |
| Multi Flow Pump (PINTO:USDC) | [0x17A6AE8b6C25bE3f3B602806E9B4b462a411dDb9](https://basescan.org/address/0x17A6AE8b6C25bE3f3B602806E9B4b462a411dDb9) |
| Multi Flow Pump (all other Pinto Wells) | [0xBA51AAaA66DaB6c236B356ad713f759c206DcB93](https://basescan.org/address/0xBA51AAaA66DaB6c236B356ad713f759c206DcB93) |
| Fee-Enabled Upgradable Well (whitelisted Wells) | [0x43099B75CEB4aE0cE8B2f7182518aD4f8A6222dE](https://basescan.org/address/0x43099B75CEB4aE0cE8B2f7182518aD4f8A6222dE) |
| Well Fee Settings | [0x3910E6dBcDA04671c72eD647a0844bB4AF28B625](https://basescan.org/address/0x3910E6dBcDA04671c72eD647a0844bB4AF28B625) |
| Original Upgradable Well (formerly whitelisted Wells) | [0xBA510990a720725Ab1F9a0D231F045fc906909f4](https://basescan.org/address/0xBA510990a720725Ab1F9a0D231F045fc906909f4) |
| Original Well Implementation (not upgradable) | [0xBA5100A00aa91589b02D094AdbE38aA7F13B4b50](https://basescan.org/address/0xBA5100A00aa91589b02D094AdbE38aA7F13B4b50) |

Source code: the [Pinto Exchange repository](https://github.com/pinto-org/exchange) has the Aquifer, Multi Flow Pump, Constant Product 2 and the original contracts. The Pinto protocol repository has the [fee-enabled Well](https://github.com/pinto-org/protocol/blob/master/contracts/ecosystem/wells/PintoFeeWellUpgradeable.sol), the [Well fee settings](https://github.com/pinto-org/protocol/blob/master/contracts/ecosystem/wells/PintoFeeSettings.sol) and the [Stable 2 Well Function used by PINTO:USDC](https://github.com/pinto-org/protocol/blob/master/contracts/ecosystem/wells/functions/PintoStable2.sol). See [Audits](audits.md) for the versions that audits covered.

### Wells on Pinto Deposit Whitelist <a href="#whitelisted-beanstalk-wells" id="whitelisted-beanstalk-wells"></a>

| Contract         | Base Address                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------------- |
| PINTO:cbETH Well | [0x3e111115A82dF6190e36ADf0d552880663A4dBF1](https://basescan.org/address/0x3e111115A82dF6190e36ADf0d552880663A4dBF1) |
| PINTO:cbBTC Well | [0x3e11226fe3d85142B734ABCe6e58918d5828d1b4](https://basescan.org/address/0x3e11226fe3d85142B734ABCe6e58918d5828d1b4) |
| PINTO:USDC Well  | [0x3e1133aC082716DDC3114bbEFEeD8B1731eA9cb1](https://basescan.org/address/0x3e1133aC082716DDC3114bbEFEeD8B1731eA9cb1) |

The [current Pinto whitelist](https://docs.pinto.money/resources/contracts#current-deposit-whitelist) includes these three Wells. [PI-18](https://pinto.money/pi/18/) changed the Pump for PINTO:USDC. The Well addresses stayed the same.

### Formerly whitelisted Wells

| Contract | Base Address |
| --- | --- |
| PINTO:WETH Well  | [0x3e11001CfbB6dE5737327c59E10afAB47B82B5d3](https://basescan.org/address/0x3e11001CfbB6dE5737327c59E10afAB47B82B5d3) |
| PINTO:WSOL Well  | [0x3e11444c7650234c748D743D8d374fcE2eE5E6C9](https://basescan.org/address/0x3e11444c7650234c748D743D8d374fcE2eE5E6C9) |
| PINTO:wstETH Well | [0x3e1155245FF9a6a019Bc35827e801c6ED2CE91b9](https://basescan.org/address/0x3e1155245FF9a6a019Bc35827e801c6ED2CE91b9) |

### Current Well implementations

Each Well address is a proxy. The proxy points to a copy of the Upgradable Well that stores the settings of that Well. The Aquifer deployed each copy. The Well addresses above stay the same when a copy is replaced.

| Well | Well Function | Current implementation |
| --- | --- | --- |
| PINTO:cbETH | Constant Product 2 | [0x613865aD9D67d284A0985a5b7D7574058458e558](https://basescan.org/address/0x613865aD9D67d284A0985a5b7D7574058458e558) |
| PINTO:cbBTC | Constant Product 2 | [0x708cC27C9Ea9f9BAD6D9B43261d27730D4904b68](https://basescan.org/address/0x708cC27C9Ea9f9BAD6D9B43261d27730D4904b68) |
| PINTO:USDC | Stable 2 | [0x06755615792fB9A6dff4196012302bB2BccD1263](https://basescan.org/address/0x06755615792fB9A6dff4196012302bB2BccD1263) |
| PINTO:WETH | Constant Product 2 | [0x8cab609400b70eC65973A1Ad4DF63193B82D43c1](https://basescan.org/address/0x8cab609400b70eC65973A1Ad4DF63193B82D43c1) |
| PINTO:WSOL | Constant Product 2 | [0x92bc83f67D8F2C1F668969D2eEd72325F4B726Cc](https://basescan.org/address/0x92bc83f67D8F2C1F668969D2eEd72325F4B726Cc) |
| PINTO:wstETH | Constant Product 2 | [0x3e11AfD88f9987dF06557ee84d8a38879b0503B0](https://basescan.org/address/0x3e11AfD88f9987dF06557ee84d8a38879b0503B0) |

The Pinto Protocol owns all six Wells. The Pinto Contract Multisig (PCM) owns the Well fee settings.

### Tokens on Base <a href="#tokens-on-arbitrum" id="tokens-on-arbitrum"></a>

| Contract | Base Address                                                                                                          |
| -------- | --------------------------------------------------------------------------------------------------------------------- |
| Pinto    | [0xb170000aeeFa790fa61D6e837d1035906839a3c8](https://basescan.org/address/0xb170000aeeFa790fa61D6e837d1035906839a3c8) |
| WETH     | [0x4200000000000000000000000000000000000006](https://basescan.org/address/0x4200000000000000000000000000000000000006) |
| cbETH    | [0x2Ae3F1Ec7F1F5012CFEab0185bfc7aa3cf0DEc22](https://basescan.org/address/0x2Ae3F1Ec7F1F5012CFEab0185bfc7aa3cf0DEc22) |
| cbBTC    | [0xcbB7C0000aB88B473b1f5aFd9ef808440eed33Bf](https://basescan.org/address/0xcbB7C0000aB88B473b1f5aFd9ef808440eed33Bf) |
| USDC     | [0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913](https://basescan.org/address/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913) |
| wstETH   | [0xc1CBa3fCea344f92D9239c08C0568f6F2F0ee452](https://basescan.org/address/0xc1CBa3fCea344f92D9239c08C0568f6F2F0ee452) |
| WSOL     | [0x1C61629598e4a901136a81BC138E5828dc150d67](https://basescan.org/address/0x1C61629598e4a901136a81BC138E5828dc150d67) |

### Other <a href="#ecosystem-on-arbitrum" id="ecosystem-on-arbitrum"></a>

| Contract | Base Address                                                                                                          |
| -------- | --------------------------------------------------------------------------------------------------------------------- |
| Pipeline | [0xb1bE0001f5a373b69b1E132b420e6D9687155e80](https://basescan.org/address/0xb1bE0001f5a373b69b1E132b420e6D9687155e80) |
| Pinto    | See [Pinto docs](https://docs.pinto.money/resources/contracts)                                                        |
