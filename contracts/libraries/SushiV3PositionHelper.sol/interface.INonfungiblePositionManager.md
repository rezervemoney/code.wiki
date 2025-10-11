# INonfungiblePositionManager
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/9c52d39d3cd7c994c18a6a66fc2dc228775612c0/contracts/libraries/SushiV3PositionHelper.sol)


## Functions
### factory


```solidity
function factory() external view returns (address);
```

### positions


```solidity
function positions(uint256 tokenId)
    external
    view
    returns (
        uint96 nonce,
        address operator,
        address token0,
        address token1,
        uint24 fee,
        int24 tickLower,
        int24 tickUpper,
        uint128 liquidity,
        uint256 feeGrowthInside0LastX128,
        uint256 feeGrowthInside1LastX128,
        uint128 tokensOwed0,
        uint128 tokensOwed1
    );
```

