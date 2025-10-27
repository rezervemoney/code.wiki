# IUniswapV2Pair
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/interfaces/IUniswapV2Pair.sol)

**Inherits:**
[IUniswapV2ERC20](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IUniswapV2ERC20.sol/interface.IUniswapV2ERC20.md)


## Functions
### token0


```solidity
function token0() external pure returns (address);
```

### token1


```solidity
function token1() external pure returns (address);
```

### swap


```solidity
function swap(uint256 amount0Out, uint256 amount1Out, address to, bytes calldata data) external;
```

### getReserves


```solidity
function getReserves() external view returns (uint112 reserve0, uint112 reserve1, uint32 blockTimestampLast);
```

### mint


```solidity
function mint(address to) external returns (uint256 liquidity);
```

### sync


```solidity
function sync() external;
```

