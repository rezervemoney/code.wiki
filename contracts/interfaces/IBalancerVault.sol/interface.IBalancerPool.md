# IBalancerPool
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/033ef9e8be9abfcd85d30805a2afd301a98ee9b7/contracts/interfaces/IBalancerVault.sol)

**Inherits:**
IERC20


## Functions
### getNormalizedWeights


```solidity
function getNormalizedWeights() external view returns (uint256[] memory);
```

### getTokens


```solidity
function getTokens() external view returns (IERC20[] memory);
```

### getTokenInfo


```solidity
function getTokenInfo()
    external
    view
    returns (
        IERC20[] memory tokens,
        BalancerTokenInfo[] memory tokenInfo,
        uint256[] memory balancesRaw,
        uint256[] memory lastBalancesLiveScaled18
    );
```

## Structs
### BalancerTokenInfo

```solidity
struct BalancerTokenInfo {
    uint256 balancesRaw;
    address tokens;
    bool what;
}
```

