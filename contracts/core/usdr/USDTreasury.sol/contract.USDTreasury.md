# USDTreasury
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/core/usdr/USDTreasury.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ReentrancyGuardUpgradeable, [IUSDTreasury](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IUSDTreasury.sol/interface.IUSDTreasury.md)

USDR is a stablecoin that is used to lock debt for the protocol

This contract is used to manage the USDR token and the assets that are backed by it


## State Variables
### MAX_DEVIATION
The maximum deviation allowed for the price of an asset


```solidity
uint256 public immutable MAX_DEVIATION = 0.001e18
```


### BURN_CANCEL_TIME

```solidity
uint256 public constant BURN_CANCEL_TIME = 1 days
```


### usdr
The USDR token


```solidity
IApp public override usdr
```


### appOracle
The App Oracle


```solidity
IAppOracle public override appOracle
```


### _assetInfos

```solidity
mapping(IERC20 asset => AssetInfo assetInfo) private _assetInfos
```


### _assets

```solidity
EnumerableSet.AddressSet private _assets
```


### _pendingBurns

```solidity
mapping(address who => PendingBurn pendingBurn) private _pendingBurns
```


## Functions
### initialize

Initialize the contract


```solidity
function initialize(address _authority, address _usdr, address _appOracle) external reinitializer(3);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_usdr`|`address`|The address of the USDR token|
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


### pendingBurn


```solidity
function pendingBurn(address who) external view override returns (PendingBurn memory);
```

### mint

Mint function is only callable by the policy


```solidity
function mint(IERC20 asset, address account_, uint256 amount_)
    external
    nonReentrant
    whenNotPaused
    returns (uint256 mintAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to mint against|
|`account_`|`address`|The address of the recipient|
|`amount_`|`uint256`|The amount of tokens to mint|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`mintAmount`|`uint256`|The amount of tokens minted|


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


```solidity
function burn(uint256 amountToBurn, IERC20 asset)
    external
    whenNotPaused
    nonReentrant
    returns (uint256 redeemAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amountToBurn`|`uint256`|The amount of tokens to burn|
|`asset`|`IERC20`|The asset to burn|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`redeemAmount`|`uint256`|The amount of tokens redeemed|


### completeBurn


```solidity
function completeBurn() external override nonReentrant;
```

### cancelBurn


```solidity
function cancelBurn() external override nonReentrant;
```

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

This function is used to check the deviation of the current price and the oracle price


```solidity
function _checkDeviation(uint256 currentPrice, uint256 oraclePrice) internal pure;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`currentPrice`|`uint256`|The current price|
|`oraclePrice`|`uint256`|The oracle price|


### _getMintPriceAndCheckDeviation

This function is used to get the mint price and check the deviation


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

This function is used to get the redeem price and check the deviation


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

This function is used to check if the asset is valid


```solidity
function _checkValidAsset(IERC20 asset) internal view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|


### _getOneUnitOfAsset

This function is used to get the one unit of the asset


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


### _getAssetPrice

This function is used to get the price of the asset


```solidity
function _getAssetPrice(IERC20 asset) internal view returns (uint256 price);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`price`|`uint256`|The price of the asset|


