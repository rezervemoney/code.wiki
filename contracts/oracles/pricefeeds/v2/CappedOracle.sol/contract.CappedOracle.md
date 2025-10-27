# CappedOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/oracles/pricefeeds/v2/CappedOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)

This contract takes an oracle and reverts if the price is outside of a certain range

Uses a percentage-based deviation check to ensure oracle reliability


## State Variables
### oracle
The oracle to cap


```solidity
IOracleV2 public oracle
```


### maxUpperBoundUsd
Maximum allowed upper bound for USD


```solidity
uint256 public maxUpperBoundUsd
```


### maxLowerBoundUsd
Maximum allowed lower bound for USD


```solidity
uint256 public maxLowerBoundUsd
```


### maxUpperBoundRzr
Maximum allowed upper bound for RZR


```solidity
uint256 public maxUpperBoundRzr
```


### maxLowerBoundRzr
Maximum allowed lower bound for RZR


```solidity
uint256 public maxLowerBoundRzr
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
constructor(
    IOracleV2 _oracle,
    uint256 _maxUpperBoundUsd,
    uint256 _maxLowerBoundUsd,
    uint256 _maxUpperBoundRzr,
    uint256 _maxLowerBoundRzr,
    address _asset
) ;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oracle`|`IOracleV2`|Oracle|
|`_maxUpperBoundUsd`|`uint256`|Maximum allowed upper bound for USD|
|`_maxLowerBoundUsd`|`uint256`|Maximum allowed lower bound for USD|
|`_maxUpperBoundRzr`|`uint256`|Maximum allowed upper bound for RZR|
|`_maxLowerBoundRzr`|`uint256`|Maximum allowed lower bound for RZR|
|`_asset`|`address`||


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


