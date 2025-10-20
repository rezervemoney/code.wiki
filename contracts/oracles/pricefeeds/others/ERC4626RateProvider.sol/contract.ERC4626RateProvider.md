# ERC4626RateProvider
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/oracles/pricefeeds/others/ERC4626RateProvider.sol)

**Inherits:**
[IRateProvider](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IRateProvider.sol/interface.IRateProvider.md)

Returns an 18 decimal fixed point number that is the exchange rate of the
shares of an ERC4626 to the underlying asset


## State Variables
### erc4626

```solidity
IERC4626 public immutable erc4626
```


### fixedPointOne

```solidity
uint256 public immutable fixedPointOne
```


## Functions
### constructor


```solidity
constructor(IERC4626 _erc4626) ;
```

### getRate


```solidity
function getRate() external view override returns (uint256);
```

