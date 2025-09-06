# BoostedBalanceChecker
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/cdbb7f18fee48a117d03fc86c201100b056b7001/contracts/periphery/ui-helpers/BoostedBalanceChecker.sol)


## State Variables
### convertible

```solidity
IAppConvertibles public immutable convertible;
```


## Functions
### constructor


```solidity
constructor(address _convertible);
```

### balanceOf


```solidity
function balanceOf(address user) external view returns (uint256 boostedBalance);
```

### totalSupply


```solidity
function totalSupply() external view returns (uint256 _totalSupply);
```

