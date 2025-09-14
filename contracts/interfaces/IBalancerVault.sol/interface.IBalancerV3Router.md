# IBalancerV3Router
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/8c4351adf5679577daf2434e9968b1907495c791/contracts/interfaces/IBalancerVault.sol)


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

