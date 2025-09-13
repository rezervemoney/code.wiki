# IBalancerVault
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/55ed7511931a16f591cb9fe32eeb45dd9335139c/contracts/interfaces/IBalancerVault.sol)


## Functions
### getPoolData


```solidity
function getPoolData(address pool) external view returns (BalancerPoolData memory);
```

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

## Structs
### BalancerTokenInfo

```solidity
struct BalancerTokenInfo {
    BalancerTokenType tokenType;
    address rateProvider;
    bool paysYieldFees;
}
```

### BalancerPoolData

```solidity
struct BalancerPoolData {
    bytes32 poolConfigBits;
    IERC20[] tokens;
    BalancerTokenInfo[] tokenInfo;
    uint256[] balancesRaw;
    uint256[] balancesLiveScaled18;
    uint256[] tokenRates;
    uint256[] decimalScalingFactors;
}
```

## Enums
### BalancerTokenType

```solidity
enum BalancerTokenType {
    STANDARD,
    WITH_RATE
}
```

