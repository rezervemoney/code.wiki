# MockOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/7ca82c12d6bab65a3aba9cc5a63c734b02bc25b9/contracts/mocks/MockOracle.sol)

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

