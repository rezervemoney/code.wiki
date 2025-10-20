# ShadowLPOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/oracles/pricefeeds/v2/ShadowLPOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)

This contract fetches the price from a shadow LP pair

Do not use this by any means use this contract directly in any onchain code. Use it only for frontend

Price is returned in 18 decimals


## State Variables
### decimalOffset
The decimal offset


```solidity
uint256 public decimalOffset
```


### quoteToken
The quote token


```solidity
IERC20Metadata public quoteToken
```


### baseToken
The base token


```solidity
IERC20Metadata public baseToken
```


### asset
The asset


```solidity
IERC20Metadata public immutable asset
```


## Functions
### constructor

Constructor


```solidity
constructor(IShadowLP _amm, address _baseToken) ;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amm`|`IShadowLP`|The shadow LP pair|
|`_baseToken`|`address`|The base token|


### getPriceForAmount

Get the price of an asset for a given amount

If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP


```solidity
function getPriceForAmount(uint256 amount)
    external
    view
    override
    returns (uint256 rzrAssets, uint256 usdAssets, uint256 lastUpdatedAt);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of the asset to get the price of|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAssets`|`uint256`|The amount of RZR assets|
|`usdAssets`|`uint256`|The amount of USD assets|
|`lastUpdatedAt`|`uint256`|The timestamp of the last update|


