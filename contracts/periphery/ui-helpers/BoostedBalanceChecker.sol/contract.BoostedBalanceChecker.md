# BoostedBalanceChecker
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/684d533d5e2d9d7fd83925283648c8a02aa3225f/contracts/periphery/ui-helpers/BoostedBalanceChecker.sol)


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

