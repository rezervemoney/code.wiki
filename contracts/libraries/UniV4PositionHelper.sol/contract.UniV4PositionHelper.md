# UniV4PositionHelper
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/5331dd38f5b75feafed48e2010201cb8ba61cfef/contracts/libraries/UniV4PositionHelper.sol)

Helper contract for getting current token amounts in Uniswap V4 positions


## Functions
### getPositionAmounts

Get the current amounts of token0 and token1 in a Uniswap V4 position


```solidity
function getPositionAmounts(address positionManager, address poolManager, uint256 tokenId)
    internal
    view
    returns (uint256 amount0, uint256 amount1, address token0, address token1);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionManager`|`address`|The address of the Uniswap V4 PositionManager contract|
|`poolManager`|`address`|The address of the Uniswap V4 PoolManager contract|
|`tokenId`|`uint256`|The NFT token ID of the position|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`amount0`|`uint256`|The current amount of token0 in the position|
|`amount1`|`uint256`|The current amount of token1 in the position|
|`token0`|`address`||
|`token1`|`address`||


