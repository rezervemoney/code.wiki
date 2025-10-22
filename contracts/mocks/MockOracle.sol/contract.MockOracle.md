# MockOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/mocks/MockOracle.sol)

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

