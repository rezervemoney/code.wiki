# IOracleV2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/da1b534cc12699fb2f4ebd81479a94a4b02102a1/contracts/interfaces/IOracleV2.sol)


## Functions
### asset

Get the asset of the oracle


```solidity
function asset() external view returns (IERC20Metadata);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IERC20Metadata`|asset The address of the asset|


### getPriceForAmount

Get the price of an asset for a given amount

*If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP*


```solidity
function getPriceForAmount(uint256 amount)
    external
    view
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


