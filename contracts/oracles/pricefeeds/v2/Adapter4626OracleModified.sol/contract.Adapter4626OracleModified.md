# Adapter4626OracleModified
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/oracles/pricefeeds/v2/Adapter4626OracleModified.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)


## State Variables
### VAULT

```solidity
IERC4626 public immutable VAULT
```


### multiplier

```solidity
uint256 public immutable multiplier
```


### asset

```solidity
IERC20Metadata public immutable asset
```


## Functions
### constructor


```solidity
constructor(IERC4626 _vault, address _asset, uint256 _multiplier) ;
```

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


