# MockOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/74fcb7c1a91758c9904b48216e5d7163a5901d10/contracts/mocks/MockOracle.sol)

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

