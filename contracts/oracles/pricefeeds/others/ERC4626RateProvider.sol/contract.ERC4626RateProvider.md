# ERC4626RateProvider
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/6fdd612cd60f320cc4a715fe35b945ecf89f7578/contracts/oracles/pricefeeds/others/ERC4626RateProvider.sol)

**Inherits:**
[IRateProvider](/contracts/interfaces/IRateProvider.sol/interface.IRateProvider.md)

Returns an 18 decimal fixed point number that is the exchange rate of the
shares of an ERC4626 to the underlying asset


## State Variables
### erc4626

```solidity
IERC4626 public immutable erc4626;
```


### fixedPointOne

```solidity
uint256 public immutable fixedPointOne;
```


## Functions
### constructor


```solidity
constructor(IERC4626 _erc4626);
```

### getRate


```solidity
function getRate() external view override returns (uint256);
```

