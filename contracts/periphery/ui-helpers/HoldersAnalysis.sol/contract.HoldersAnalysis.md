# HoldersAnalysis
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/46b3093b2ab410d83135d3d965c8ce464d21d98a/contracts/periphery/ui-helpers/HoldersAnalysis.sol)


## State Variables
### appOracle

```solidity
IAppOracle public immutable appOracle;
```


## Functions
### constructor


```solidity
constructor(address _appOracle);
```

### getInfoAboutHolders

Get all protocol information for a user


```solidity
function getInfoAboutHolders(address[] memory users, address[] memory tokens)
    external
    view
    returns (HolderResponse[] memory response);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`users`|`address[]`|The addresses of the users|
|`tokens`|`address[]`|The addresses of the tokens|


### getHolderBalance


```solidity
function getHolderBalance(address user, address token) public view returns (HolderBalance memory balance);
```

## Structs
### HolderBalance

```solidity
struct HolderBalance {
    address token;
    uint256 rzrValue;
    uint256 usdValue;
}
```

### HolderResponse

```solidity
struct HolderResponse {
    address user;
    HolderBalance[] balances;
}
```

