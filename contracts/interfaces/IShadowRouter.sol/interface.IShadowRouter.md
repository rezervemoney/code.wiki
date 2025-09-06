# IShadowRouter
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/f534c112084c4ce1c39530148ab7177a3227a48e/contracts/interfaces/IShadowRouter.sol)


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

