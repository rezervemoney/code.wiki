# ITokenOracleE18
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/033ef9e8be9abfcd85d30805a2afd301a98ee9b7/contracts/interfaces/ITokenOracleE18.sol)


## Functions
### tokenDecimals


```solidity
function tokenDecimals() external view returns (uint256);
```

### tokenOracleDecimals


```solidity
function tokenOracleDecimals() external view returns (uint256);
```

### priceInAppE18


```solidity
function priceInAppE18() external view returns (int256 value, uint256 updatedAt);
```

### priceInAppE18ForAmount


```solidity
function priceInAppE18ForAmount(uint256 _amount) external view returns (int256 value, uint256 updatedAt);
```

