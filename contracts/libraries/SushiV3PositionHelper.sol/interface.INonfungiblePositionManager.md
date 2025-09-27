# INonfungiblePositionManager
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4d4c0b2ef7baba2bd023a0b55e1e26aba311ac06/contracts/libraries/SushiV3PositionHelper.sol)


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

