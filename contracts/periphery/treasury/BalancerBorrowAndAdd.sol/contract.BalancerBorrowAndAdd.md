# BalancerBorrowAndAdd
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/periphery/treasury/BalancerBorrowAndAdd.sol)

**Inherits:**
[EulerBorrowerHelper](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/treasury/EulerBorrowerHelper.sol/abstract.EulerBorrowerHelper.md)


## State Variables
### router

```solidity
IBalancerV3Router public immutable router
```


### odos

```solidity
address public immutable odos
```


### permit2

```solidity
IPermit2 public immutable permit2
```


### pool

```solidity
IBalancerPool public pool
```


## Functions
### constructor


```solidity
constructor(
    address _evc,
    address _borrowVault,
    address _collateralVault,
    address _balancerV3Router,
    address _odos,
    address _permit2
) EulerBorrowerHelper(_evc, _borrowVault, _collateralVault);
```

### initialize


```solidity
function initialize(address _pool, address _authority) external initializer;
```

### borrowAndAdd


```solidity
function borrowAndAdd(
    uint256 collateralToAdd,
    uint256 debtToBorrow,
    bytes calldata odosCallData,
    IERC20 tokenOut,
    uint256 minSwapOut,
    uint256 rzrToMint,
    uint256 minBptAmountOut
)
    external
    onlyReserveManager
    whenNotKilled
    returns (uint256[] memory amountsIn, uint256 swapOut, uint256 bptAmountOut);
```

### _getTokenBalances


```solidity
function _getTokenBalances() internal view returns (uint256[] memory amountsIn);
```

### _approve


```solidity
function _approve(address token) internal;
```

### estimateBptOutput


```solidity
function estimateBptOutput(uint256[] memory amountsIn) external view returns (uint256 bptEstimate);
```

### _purge


```solidity
function _purge(address token) internal;
```

