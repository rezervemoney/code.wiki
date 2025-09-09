# IBalancerPool
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/45c75a9ac49994c3042fc45d5c1a6bbe01ce0437/contracts/interfaces/IBalancerVault.sol)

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

