# BoostedBalanceChecker
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/cac7761632a5a4a7b289018ad5e780223dcd70fa/contracts/periphery/ui-helpers/BoostedBalanceChecker.sol)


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

