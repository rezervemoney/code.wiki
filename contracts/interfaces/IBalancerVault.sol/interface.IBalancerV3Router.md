# IBalancerV3Router
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/7ca82c12d6bab65a3aba9cc5a63c734b02bc25b9/contracts/interfaces/IBalancerVault.sol)


## Functions
### addLiquidityProportional


```solidity
function addLiquidityProportional(
    address pool,
    uint256[] memory maxAmountsIn,
    uint256 exactBptAmountOut,
    bool wethIsEth,
    bytes memory userData
) external payable returns (uint256[] memory amountsIn);
```

