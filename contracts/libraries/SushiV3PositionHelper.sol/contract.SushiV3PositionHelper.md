# SushiV3PositionHelper
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/f70c1d99a9695baed66010d093f92a43d1d63471/contracts/libraries/SushiV3PositionHelper.sol)

Helper contract for getting current token amounts in Uniswap V3 positions


## Functions
### getPositionAmounts

Get the current amounts of token0 and token1 in a Uniswap V3 position


```solidity
function getPositionAmounts(address positionManager, address poolAddress, uint256 tokenId)
    internal
    view
    returns (uint256 amount0, uint256 amount1, address token0, address token1);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionManager`|`address`|The address of the Uniswap V3 NonfungiblePositionManager contract|
|`poolAddress`|`address`||
|`tokenId`|`uint256`|The NFT token ID of the position|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`amount0`|`uint256`|The current amount of token0 in the position|
|`amount1`|`uint256`|The current amount of token1 in the position|
|`token0`|`address`|The address of token0|
|`token1`|`address`|The address of token1|


