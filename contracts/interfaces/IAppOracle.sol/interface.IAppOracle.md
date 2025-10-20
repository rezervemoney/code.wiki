# IAppOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/interfaces/IAppOracle.sol)


## Functions
### initialize

Initializes the AppOracle contract

This function is only callable once


```solidity
function initialize(address _authority, address _app) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The address of the authority contract|
|`_app`|`address`|The address of the app contract|


### updateOracle

Update the oracle for a token


```solidity
function updateOracle(address token, address oracle, uint256 maxStaleness) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The token address|
|`oracle`|`address`|The oracle contract|
|`maxStaleness`|`uint256`||


### getPrice

Get the price for a token


```solidity
function getPrice(address token) external view returns (uint256 rzrAmount, uint256 usdAmount, uint256 lastUpdatedAt);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The token address|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAmount`|`uint256`|The token price in RZR|
|`usdAmount`|`uint256`|The token price in USD|
|`lastUpdatedAt`|`uint256`|The timestamp of the last update|


### getPriceForAmount

Get the price for a token in RZR for an amount


```solidity
function getPriceForAmount(address token, uint256 amount)
    external
    view
    returns (uint256 rzrAmount, uint256 usdAmount, uint256 lastUpdatedAt);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The token address|
|`amount`|`uint256`|The amount of the token|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAmount`|`uint256`|The token price in RZR for the amount|
|`usdAmount`|`uint256`|The token price in USD for the amount|
|`lastUpdatedAt`|`uint256`|The timestamp of the last update|


### getPriceForAmountInFloor

Get the price for a token in RZR for an amount in the floor price


```solidity
function getPriceForAmountInFloor(address token, uint256 amount)
    external
    view
    returns (uint256 rzrAmount, uint256 usdAmount, uint256 lastUpdatedAt);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The token address|
|`amount`|`uint256`|The amount of the token|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAmount`|`uint256`|The token price in RZR for the amount|
|`usdAmount`|`uint256`|The token price in USD for the amount|
|`lastUpdatedAt`|`uint256`|The timestamp of the last update|


### getTokenPrice

Get the floor price for RZR


```solidity
function getTokenPrice() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|price The RZR floor price|


### setTokenPrice

Set the floor price for RZR


```solidity
function setTokenPrice(uint256 newFloorPrice) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`newFloorPrice`|`uint256`|The new RZR price|


## Events
### OracleUpdated

```solidity
event OracleUpdated(address indexed token, address indexed oracle, uint256 maxStaleness);
```

### FloorPriceUpdated

```solidity
event FloorPriceUpdated(uint256 oldPrice, uint256 newPrice);
```

### PriceFetched

```solidity
event PriceFetched(
    address indexed token, uint256 amount, uint256 rzrAmount, uint256 usdAmount, uint256 lastUpdatedAt
);
```

## Errors
### OracleNotFound

```solidity
error OracleNotFound(address token);
```

### OracleAlreadyExists

```solidity
error OracleAlreadyExists(address token);
```

### OracleInactive

```solidity
error OracleInactive(address token);
```

### InvalidOracleAddress

```solidity
error InvalidOracleAddress();
```

### InvalidTokenAddress

```solidity
error InvalidTokenAddress();
```

