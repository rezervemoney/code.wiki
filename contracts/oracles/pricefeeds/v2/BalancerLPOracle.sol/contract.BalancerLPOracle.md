# BalancerLPOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/oracles/pricefeeds/v2/BalancerLPOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)

An oracle for a Balancer LP token.


## State Variables
### vault
The Balancer vault


```solidity
IBalancerVault public immutable vault
```


### appOracle
The app oracle


```solidity
IAppOracle public immutable appOracle
```


### asset
Get the asset of the oracle


```solidity
IERC20Metadata public immutable asset
```


## Functions
### constructor

Constructor


```solidity
constructor(address _vault, address _balancerLP, IAppOracle _appOracle) ;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_vault`|`address`|The Balancer vault|
|`_balancerLP`|`address`|The Balancer pool|
|`_appOracle`|`IAppOracle`|The app oracle|


### getPriceForAmount

Get the price of an asset for a given amount

If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP


```solidity
function getPriceForAmount(uint256 amount)
    public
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


### _checkOracle


```solidity
function _checkOracle(IERC20 token) internal view;
```

