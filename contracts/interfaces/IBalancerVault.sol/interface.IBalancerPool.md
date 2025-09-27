# IBalancerPool
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/6a50abec469c49acc350533f6f8f6f9dc75df4cb/contracts/interfaces/IBalancerVault.sol)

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

