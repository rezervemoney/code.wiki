# IBalancerV3Router
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/0758c446b747c612d115965fe37010bc8da9208e/contracts/interfaces/IBalancerVault.sol)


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

