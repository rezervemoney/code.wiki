# ManualOracle4626E18
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/oracles/pricefeeds/v2/ManualOracle4626E18.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md), Ownable

An oracle that allows the operator to set the price.

This oracle is used to set the price of a token.

The operator is the address that can set the price.

The price is set in 1e18.


## State Variables
### priceUsd
The price in USD


```solidity
uint256 public priceUsd
```


### priceRzr
The price in RZR


```solidity
uint256 public priceRzr
```


### rateProvider

```solidity
IRateProvider public immutable rateProvider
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
constructor(uint256 _priceRzr, uint256 _priceUsd, address _asset, address _rateProvider) Ownable(msg.sender);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_priceRzr`|`uint256`|The initial price in RZR|
|`_priceUsd`|`uint256`|The initial price in USD|
|`_asset`|`address`|The asset|
|`_rateProvider`|`address`|The rate provider|


### setPrice

Sets the price


```solidity
function setPrice(uint256 _priceUsd, uint256 _priceRzr) external onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_priceUsd`|`uint256`|The price in USD|
|`_priceRzr`|`uint256`|The price in RZR|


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


## Events
### PriceSet
Event emitted when the price is set


```solidity
event PriceSet(uint256 priceUsd, uint256 priceRzr);
```

