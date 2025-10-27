# MockOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/mocks/MockOracle.sol)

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

