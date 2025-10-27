# SpectraLPOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/oracles/pricefeeds/v2/SpectraLPOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)


## State Variables
### FEED_ASSET
The Chainlink price feed for asset pricing


```solidity
IOracleV2 public immutable FEED_ASSET
```


### pool

```solidity
address public pool
```


### pt

```solidity
ISpectraPrincipalToken public pt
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
constructor(address _pool, IOracleV2 _priceFeedAsset, uint32 _twapDuration) ;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_pool`|`address`|The address of the Spectra pool|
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


### getLpToIBTRate


```solidity
function getLpToIBTRate() public view returns (uint256);
```

