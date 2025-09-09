# ITokenOracleE18
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/87a30f8156cf009ff9ad037ca3c5fd48a6dedb0c/contracts/interfaces/ITokenOracleE18.sol)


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

