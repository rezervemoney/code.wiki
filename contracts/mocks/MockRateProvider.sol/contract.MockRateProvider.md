# MockRateProvider
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/mocks/MockRateProvider.sol)

**Inherits:**
[IRateProvider](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IRateProvider.sol/interface.IRateProvider.md)


## State Variables
### _rate

```solidity
uint256 private _rate
```


### owner

```solidity
address public owner
```


## Functions
### constructor


```solidity
constructor(uint256 _initialRate) ;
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

