# IMorphoChainlinkOracleV2Factory
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/72f8df83f3fc495a133929bb25d9fe6684725eba/contracts/interfaces/IMorphoOracle.sol)

**Author:**
Morpho Labs

Interface for MorphoChainlinkOracleV2Factory

**Note:**
contact: security@morpho.org


## Functions
### isMorphoChainlinkOracleV2

Whether a Chainlink oracle vault was created with the factory.


```solidity
function isMorphoChainlinkOracleV2(address target) external view returns (bool);
```

### createMorphoChainlinkOracleV2

*Here is the list of assumptions that guarantees the oracle behaves as expected:
- The vaults, if set, are ERC4626-compliant.
- The feeds, if set, are Chainlink-interface-compliant.
- Decimals passed as argument are correct.
- The base vaults's sample shares quoted as assets and the base feed prices don't overflow when multiplied.
- The quote vault's sample shares quoted as assets and the quote feed prices don't overflow when multiplied.*

*The base asset should be the collateral token and the quote asset the loan token.*


```solidity
function createMorphoChainlinkOracleV2(
    IERC4626 baseVault,
    uint256 baseVaultConversionSample,
    IAggregatorV3 baseFeed1,
    IAggregatorV3 baseFeed2,
    uint256 baseTokenDecimals,
    IERC4626 quoteVault,
    uint256 quoteVaultConversionSample,
    IAggregatorV3 quoteFeed1,
    IAggregatorV3 quoteFeed2,
    uint256 quoteTokenDecimals,
    bytes32 salt
) external returns (IMorphoOracle oracle);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`baseVault`|`IERC4626`|Base vault. Pass address zero to omit this parameter.|
|`baseVaultConversionSample`|`uint256`|The sample amount of base vault shares used to convert to underlying. Pass 1 if the base asset is not a vault. Should be chosen such that converting `baseVaultConversionSample` to assets has enough precision.|
|`baseFeed1`|`IAggregatorV3`|First base feed. Pass address zero if the price = 1.|
|`baseFeed2`|`IAggregatorV3`|Second base feed. Pass address zero if the price = 1.|
|`baseTokenDecimals`|`uint256`|Base token decimals.|
|`quoteVault`|`IERC4626`|Quote vault. Pass address zero to omit this parameter.|
|`quoteVaultConversionSample`|`uint256`|The sample amount of quote vault shares used to convert to underlying. Pass 1 if the quote asset is not a vault. Should be chosen such that converting `quoteVaultConversionSample` to assets has enough precision.|
|`quoteFeed1`|`IAggregatorV3`|First quote feed. Pass address zero if the price = 1.|
|`quoteFeed2`|`IAggregatorV3`|Second quote feed. Pass address zero if the price = 1.|
|`quoteTokenDecimals`|`uint256`|Quote token decimals.|
|`salt`|`bytes32`|The salt to use for the CREATE2.|


## Events
### CreateMorphoChainlinkOracleV2
Emitted when a new Chainlink oracle is created.


```solidity
event CreateMorphoChainlinkOracleV2(address caller, address oracle);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`caller`|`address`|The caller of the function.|
|`oracle`|`address`|The address of the Chainlink oracle.|

