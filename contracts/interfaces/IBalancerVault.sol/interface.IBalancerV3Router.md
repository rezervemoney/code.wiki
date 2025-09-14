# IBalancerV3Router
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/b28248cf9af31758f6a10424ecef636b2c70e851/contracts/interfaces/IBalancerVault.sol)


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

