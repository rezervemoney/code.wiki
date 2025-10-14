# IBalancerVault
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/46b3093b2ab410d83135d3d965c8ce464d21d98a/contracts/interfaces/IBalancerVault.sol)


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

