# ERC4626RateProvider
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/75819c48b1a3739f813906ad1ae1b895b8be8233/contracts/oracles/pricefeeds/others/ERC4626RateProvider.sol)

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

