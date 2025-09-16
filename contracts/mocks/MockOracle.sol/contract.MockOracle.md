# MockOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/6fdd612cd60f320cc4a715fe35b945ecf89f7578/contracts/mocks/MockOracle.sol)

**Inherits:**
[IOracle](/contracts/interfaces/IOracle.sol/interface.IOracle.md)


## State Variables
### _price

```solidity
uint256 private _price;
```


## Functions
### constructor


```solidity
constructor(uint256 price_);
```

### getPrice


```solidity
function getPrice() external view override returns (uint256);
```

### setPrice


```solidity
function setPrice(uint256 price_) external;
```

