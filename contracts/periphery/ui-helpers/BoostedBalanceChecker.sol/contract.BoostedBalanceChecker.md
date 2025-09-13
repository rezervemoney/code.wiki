# BoostedBalanceChecker
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/55ed7511931a16f591cb9fe32eeb45dd9335139c/contracts/periphery/ui-helpers/BoostedBalanceChecker.sol)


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

