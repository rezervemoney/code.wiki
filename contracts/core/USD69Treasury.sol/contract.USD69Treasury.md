# USD69Treasury
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/55ed7511931a16f591cb9fe32eeb45dd9335139c/contracts/core/USD69Treasury.sol)

**Inherits:**
[AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ReentrancyGuardUpgradeable, [IUSD69Treasury](/contracts/interfaces/IUSD69Treasury.sol/interface.IUSD69Treasury.md)

USD69 is a stablecoin that is used to lock debt for the protocol

*This contract is used to manage the USD69 token and the assets that are backed by it*


## State Variables
### MAX_DEVIATION
The maximum deviation allowed for the price of an asset


```solidity
uint256 public immutable MAX_DEVIATION = 0.001e18;
```


### usd69
The USD69 token


```solidity
IApp public override usd69;
```


### appOracle
The App Oracle


```solidity
IAppOracle public override appOracle;
```


### _assetInfos

```solidity
mapping(IERC20 asset => AssetInfo assetInfo) private _assetInfos;
```


### _assets

```solidity
EnumerableSet.AddressSet private _assets;
```


## Functions
### initialize

Initialize the contract


```solidity
function initialize(address _authority, address _usd69, address _appOracle) external initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_usd69`|`address`|The address of the USD69 token|
|`_appOracle`|`address`|The address of the app oracle|


### assetInfos

The Asset Info


```solidity
function assetInfos(IERC20 asset) external view override returns (AssetInfo memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`AssetInfo`|assetInfo_ The Asset Info|


### mint

Mint function is only callable by the policy

*This function is only callable by the policy*


```solidity
function mint(IERC20 asset, address account_, uint256 amount_) external nonReentrant whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to mint against|
|`account_`|`address`|The address of the recipient|
|`amount_`|`uint256`|The amount of tokens to mint|


### borrow

Borrow assets from the treasury


```solidity
function borrow(IERC20 asset, address destination, uint256 amount_) external onlyReserveManager whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to borrow|
|`destination`|`address`|The destination address for the borrowed assets|
|`amount_`|`uint256`|The amount to borrow|


### repay

Repay borrowed assets to the treasury


```solidity
function repay(IERC20 asset, uint256 amount_) external onlyReserveManager whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to repay|
|`amount_`|`uint256`|The amount to repay|


### burn

Burn function is only callable by the policy

*This function is only callable by the policy*


```solidity
function burn(uint256 amountToBurn, IERC20 asset) external whenNotPaused nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amountToBurn`|`uint256`|The amount of tokens to burn|
|`asset`|`IERC20`|The asset to burn|


### setAsset

Set asset configuration


```solidity
function setAsset(IERC20 asset, uint256 price, uint256 redeemFee, uint256 supplyCap) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to configure|
|`price`|`uint256`|The price of the asset|
|`redeemFee`|`uint256`|The redeem fee for the asset|
|`supplyCap`|`uint256`|The supply cap for the asset|


### setAssetSupplyCap

Set asset supply cap


```solidity
function setAssetSupplyCap(IERC20 asset, uint256 supplyCap) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to configure|
|`supplyCap`|`uint256`|The new supply cap|


### disableAsset

Disable an asset


```solidity
function disableAsset(IERC20 asset) external onlyGuardianOrGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to pause|


### enableAsset

Enable an asset


```solidity
function enableAsset(IERC20 asset) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to unpause|


### assets

Get the assets


```solidity
function assets() external view returns (address[] memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address[]`|assets_ The assets|


### _checkDeviation

*This function is used to check the deviation of the mint price and the redeem price*


```solidity
function _checkDeviation(uint256 mintPrice, uint256 redeemPrice) internal pure;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`mintPrice`|`uint256`|The mint price|
|`redeemPrice`|`uint256`|The redeem price|


### _getMintPriceAndCheckDeviation

*This function is used to get the mint price and check the deviation*


```solidity
function _getMintPriceAndCheckDeviation(IERC20 asset) internal view returns (uint256 mintPrice);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`mintPrice`|`uint256`|The mint price|


### _getRedeemPriceAndCheckDeviation

*This function is used to get the redeem price and check the deviation*


```solidity
function _getRedeemPriceAndCheckDeviation(IERC20 asset)
    internal
    view
    returns (uint256 redeemPrice, uint256 redeemPriceWithFee);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`redeemPrice`|`uint256`|The redeem price|
|`redeemPriceWithFee`|`uint256`|The redeem price with fee|


### _checkValidAsset

*This function is used to check if the asset is valid*


```solidity
function _checkValidAsset(IERC20 asset) internal view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|


### _getOneUnitOfAsset

*This function is used to get the one unit of the asset*


```solidity
function _getOneUnitOfAsset(IERC20 asset) internal view returns (uint256 amount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The one unit of the asset|


