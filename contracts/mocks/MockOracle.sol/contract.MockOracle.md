# MockOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/mocks/MockOracle.sol)

**Inherits:**
[IOracle](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracle.sol/interface.IOracle.md)


## State Variables
### _price

```solidity
uint256 private _price
```


## Functions
### constructor


```solidity
constructor(uint256 price_) ;
```

### getPrice


```solidity
function getPrice() external view override returns (uint256);
```

### setPrice


```solidity
function setPrice(uint256 price_) external;
```

