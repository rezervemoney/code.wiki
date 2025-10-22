# PendleLPOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/oracles/pricefeeds/v2/PendleLPOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)


## State Variables
### FEED_ASSET
The Chainlink price feed for asset pricing


```solidity
IOracleV2 public immutable FEED_ASSET
```


### PENDLE_MARKET
The Pendle market interface


```solidity
IPMarket public immutable PENDLE_MARKET
```


### TWAP_DURATION
TWAP duration in seconds


```solidity
uint32 public immutable TWAP_DURATION
```


## Functions
### constructor

Constructor for LP oracle with Chainlink interface


```solidity
constructor(address _pendleMarketAddress, IOracleV2 _priceFeedAsset, uint32 _twapDuration) ;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_pendleMarketAddress`|`address`|The address of the Pendle LP market|
|`_priceFeedAsset`|`IOracleV2`|The Chainlink feed for underlying asset/USD pricing|
|`_twapDuration`|`uint32`|The duration of the TWAP in seconds (e.g., 1800 for 30 minutes)|


### asset

Get the asset of the oracle


```solidity
function asset() external view override returns (IERC20Metadata);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IERC20Metadata`|asset The address of the asset|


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


### getLpToAssetRate

Get the LP to asset rate using Pendle's LP oracle library

This function simulates hypothetical AMM trades using PT oracle TWAP data

The LP oracle inherently uses PT oracle through PendleLpOracleLib internal calls

Includes built-in insolvency protection for both LP and underlying assets


```solidity
function getLpToAssetRate() public view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|LP to asset rate in 18 decimals|


### getLpToSyRate

Get the LP to SY rate instead of LP to asset rate

Alternative pricing method for different use cases

SY (Standardized Yield) is the interest-bearing token wrapper


```solidity
function getLpToSyRate() public view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|LP to SY rate in 18 decimals|


