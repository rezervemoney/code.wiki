# IShadowRouter
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/7385cc5593f71816f413d7c3c153536ce8c8a383/contracts/interfaces/IShadowRouter.sol)


## Functions
### addLiquidity


```solidity
function addLiquidity(
    address tokenA,
    address tokenB,
    bool stable,
    uint256 amountADesired,
    uint256 amountBDesired,
    uint256 amountAMin,
    uint256 amountBMin,
    address to,
    uint256 deadline
) external returns (uint256 amountA, uint256 amountB, uint256 liquidity);
```

### swapExactTokensForTokens


```solidity
function swapExactTokensForTokens(
    uint256 amountIn,
    uint256 amountOutMin,
    route[] calldata routes,
    address to,
    uint256 deadline
) external returns (uint256[] memory amounts);
```

### quoteAddLiquidity


```solidity
function quoteAddLiquidity(address tokenA, address tokenB, bool stable, uint256 amountADesired, uint256 amountBDesired)
    external
    view
    returns (uint256 amountA, uint256 amountB, uint256 liquidity);
```

## Structs
### route

```solidity
struct route {
    address from;
    address to;
    bool stable;
}
```

