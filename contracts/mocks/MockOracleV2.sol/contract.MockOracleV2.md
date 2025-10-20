# MockOracleV2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/mocks/MockOracleV2.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)


## State Variables
### _priceUsd

```solidity
uint256 private _priceUsd
```


### _priceRzr

```solidity
uint256 private _priceRzr
```


### _lastUpdatedAt

```solidity
uint256 private _lastUpdatedAt
```


### asset

```solidity
IERC20Metadata public immutable asset
```


## Functions
### constructor


```solidity
constructor(uint256 priceRzr, uint256 priceUsd, address _asset) ;
```

### getPriceForAmount


```solidity
function getPriceForAmount(uint256 amount)
    external
    view
    override
    returns (uint256 rzrAssets, uint256 usdAssets, uint256 lastUpdatedAt);
```

### setPrice


```solidity
function setPrice(uint256 priceRzr_, uint256 priceUsd_) external;
```

### setPriceUsd


```solidity
function setPriceUsd(uint256 priceUsd_) external;
```

### setPriceRzr


```solidity
function setPriceRzr(uint256 priceRzr_) external;
```

### touchTimestamp


```solidity
function touchTimestamp() external;
```

