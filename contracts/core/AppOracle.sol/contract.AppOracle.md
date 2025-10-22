# AppOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/core/AppOracle.sol)

**Inherits:**
[IAppOracle](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAppOracle.sol/interface.IAppOracle.md), [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

Central repository for managing token oracles

Allows adding, updating, and removing oracles for different tokens


## State Variables
### oracles

```solidity
mapping(IERC20Metadata => IOracleV2) public oracles
```


### maxStaleness

```solidity
mapping(IERC20Metadata => uint256) public maxStaleness
```


### _floorPrice

```solidity
uint256 private _floorPrice
```


### app

```solidity
IApp public app
```


## Functions
### initialize

Initializes the AppOracle contract

This function is only callable once


```solidity
function initialize(address _authority, address _app) external initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The address of the authority contract|
|`_app`|`address`|The address of the app contract|


### updateOracle

Update the oracle for a token


```solidity
function updateOracle(address _token, address _oracle, uint256 _maxStaleness) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`||
|`_oracle`|`address`||
|`_maxStaleness`|`uint256`||


### getPrice

Get the price for a token


```solidity
function getPrice(address token) public view returns (uint256 rzrAmount, uint256 usdAmount, uint256 lastUpdatedAt);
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


### getPriceUsd

Get the price of a token in USD


```solidity
function getPriceUsd(address token) external view returns (uint256 usdAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The address of the token|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`usdAmount`|`uint256`|The price of the token in USD|


### getPriceRzr

Get the price of a token in RZR


```solidity
function getPriceRzr(address token) external view returns (uint256 rzrAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The address of the token|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAmount`|`uint256`|The price of the token in RZR|


### getPriceForAmount

Get the price for a token in RZR for an amount


```solidity
function getPriceForAmount(address token, uint256 amount)
    public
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
function setTokenPrice(uint256 newFloorPrice) external onlyPolicy;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`newFloorPrice`|`uint256`|The new RZR price|


### _checkStaleness


```solidity
function _checkStaleness(uint256 staleness, uint256 lastUpdatedAt) internal view;
```

