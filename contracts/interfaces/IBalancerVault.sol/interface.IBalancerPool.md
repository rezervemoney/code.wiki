# IBalancerPool
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/cdbb7f18fee48a117d03fc86c201100b056b7001/contracts/interfaces/IBalancerVault.sol)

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

