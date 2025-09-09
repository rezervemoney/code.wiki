# MockOracleV2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/87a30f8156cf009ff9ad037ca3c5fd48a6dedb0c/contracts/mocks/MockOracleV2.sol)

**Inherits:**
[IOracleV2](/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)


## State Variables
### _priceUsd

```solidity
uint256 private _priceUsd;
```


### _priceRzr

```solidity
uint256 private _priceRzr;
```


### _lastUpdatedAt

```solidity
uint256 private _lastUpdatedAt;
```


### asset

```solidity
IERC20Metadata public immutable asset;
```


## Functions
### constructor


```solidity
constructor(uint256 priceRzr, uint256 priceUsd, address _asset);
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

