# ILiquidityAdapter
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/bb1fa17936eed7f4dc30dbcac67544ccbed10c8e/contracts/interfaces/ILiquidityAdapter.sol)


## Functions
### tokenA

The token A of the liquidity adapter


```solidity
function tokenA() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of token A|


### tokenB

The token B of the liquidity adapter


```solidity
function tokenB() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of token B|


### addLiquidity

Add liquidity to the liquidity adapter


```solidity
function addLiquidity(uint256 amountADesired, uint256 amountBDesired, uint256 amountAMin, uint256 amountBMin)
    external
    returns (uint256 amountA, uint256 amountB, uint256 liquidity);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amountADesired`|`uint256`|The desired amount of token A|
|`amountBDesired`|`uint256`|The desired amount of token B|
|`amountAMin`|`uint256`|The minimum amount of token A to accept|
|`amountBMin`|`uint256`|The minimum amount of token B to accept|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`amountA`|`uint256`|The actual amount of token A added|
|`amountB`|`uint256`|The actual amount of token B added|
|`liquidity`|`uint256`||


### quoteAddLiquidity

Quote the amount of token A and token B needed to add liquidity


```solidity
function quoteAddLiquidity(uint256 amountADesired, uint256 amountBDesired)
    external
    view
    returns (uint256 amountA, uint256 amountB, uint256 liquidity);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amountADesired`|`uint256`|The desired amount of token A|
|`amountBDesired`|`uint256`|The desired amount of token B|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`amountA`|`uint256`|The amount of token A needed|
|`amountB`|`uint256`|The amount of token B needed|
|`liquidity`|`uint256`||


