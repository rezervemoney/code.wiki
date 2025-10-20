# AverageCappedOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/oracles/pricefeeds/v2/AverageCappedOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)

This contract takes the average of two oracle prices and reverts if they deviate too much

Uses a percentage-based deviation check to ensure oracle reliability


## State Variables
### oracle0
The first oracle


```solidity
IOracleV2 public immutable oracle0
```


### oracle1
The second oracle


```solidity
IOracleV2 public immutable oracle1
```


### maxDeviationPercent
The maximum allowed deviation


```solidity
uint256 public immutable maxDeviationPercent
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
constructor(IOracleV2 _oracle0, IOracleV2 _oracle1, uint256 _maxDeviationPercent, address _asset) ;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oracle0`|`IOracleV2`|First oracle|
|`_oracle1`|`IOracleV2`|Second oracle|
|`_maxDeviationPercent`|`uint256`|Maximum allowed deviation|
|`_asset`|`address`||


### getPriceForAmount

Get the price of an asset for a given amount

If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP


```solidity
function getPriceForAmount(uint256 amount)
    external
    view
    override
    returns (uint256 rzrAmount, uint256 usdAmount, uint256 lastUpdatedAt);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of the asset to get the price of|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAmount`|`uint256`|rzrAssets The amount of RZR assets|
|`usdAmount`|`uint256`|usdAssets The amount of USD assets|
|`lastUpdatedAt`|`uint256`|The timestamp of the last update|


### _maxDeviation

Calculate the maximum deviation between two prices


```solidity
function _maxDeviation(uint256 price0, uint256 price1) internal pure returns (uint256 deviation);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`price0`|`uint256`|The first price|
|`price1`|`uint256`|The second price|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`deviation`|`uint256`|The maximum deviation|


## Errors
### ExcessiveDeviation
Emitted when the deviation is too high


```solidity
error ExcessiveDeviation(
    uint256 usdAmount0,
    uint256 usdAmount1,
    uint256 deviationUsd,
    uint256 rzrAmount0,
    uint256 rzrAmount1,
    uint256 deviationRzr
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`usdAmount0`|`uint256`|The USD amount from oracle0|
|`usdAmount1`|`uint256`|The USD amount from oracle1|
|`deviationUsd`|`uint256`|The deviation in USD|
|`rzrAmount0`|`uint256`|The RZR amount from oracle0|
|`rzrAmount1`|`uint256`|The RZR amount from oracle1|
|`deviationRzr`|`uint256`|The deviation in RZR|

