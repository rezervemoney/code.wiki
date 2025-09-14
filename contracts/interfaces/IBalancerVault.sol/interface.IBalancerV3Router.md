# IBalancerV3Router
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/0a3e6b3e26e0b2393d6b5ddf77dd82f7f7d84758/contracts/interfaces/IBalancerVault.sol)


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

