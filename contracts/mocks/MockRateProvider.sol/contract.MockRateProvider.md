# MockRateProvider
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/801c0081d61a80c14604e3bfa7d0ef4b2b9b272b/contracts/mocks/MockRateProvider.sol)

**Inherits:**
[IRateProvider](/contracts/interfaces/IRateProvider.sol/interface.IRateProvider.md)


## State Variables
### _rate

```solidity
uint256 private _rate;
```


### owner

```solidity
address public owner;
```


## Functions
### constructor


```solidity
constructor(uint256 _initialRate);
```

### getRate


```solidity
function getRate() external view override returns (uint256);
```

### setRate


```solidity
function setRate(uint256 _newRate) external;
```

### increaseRate


```solidity
function increaseRate(uint256 _increase) external;
```

### decreaseRate


```solidity
function decreaseRate(uint256 _decrease) external;
```

## Events
### RateUpdated

```solidity
event RateUpdated(uint256 oldRate, uint256 newRate);
```

