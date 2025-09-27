# MockOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4d4c0b2ef7baba2bd023a0b55e1e26aba311ac06/contracts/mocks/MockOracle.sol)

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

