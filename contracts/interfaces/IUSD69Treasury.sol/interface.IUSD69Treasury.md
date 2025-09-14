# IUSD69Treasury
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/8c4351adf5679577daf2434e9968b1907495c791/contracts/interfaces/IUSD69Treasury.sol)

Interface for USD69 Treasury that manages asset-backed stablecoin operations


## Functions
### usd69

The USD69 token


```solidity
function usd69() external view returns (IApp usd69_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`usd69_`|`IApp`|The USD69 token|


### appOracle

The App Oracle


```solidity
function appOracle() external view returns (IAppOracle appOracle_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`appOracle_`|`IAppOracle`|The App Oracle|


### BURN_CANCEL_TIME

The burn cancel time


```solidity
function BURN_CANCEL_TIME() external view returns (uint256 burnCancelTime_);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`burnCancelTime_`|`uint256`|The burn cancel time|


### assetInfos

The Asset Info


```solidity
function assetInfos(IERC20 asset) external view returns (AssetInfo memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`AssetInfo`|assetInfo_ The Asset Info|


### initialize

Initialize the contract


```solidity
function initialize(address _authority, address _usd69, address _appOracle) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_usd69`|`address`|The address of the USD69 token|
|`_appOracle`|`address`|The address of the app oracle|


### mint

Mint function is only callable by the policy


```solidity
function mint(IERC20 asset, address account_, uint256 amount_) external returns (uint256 mintAmount);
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
function borrow(IERC20 asset, address destination, uint256 amount_) external;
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
function repay(IERC20 asset, uint256 amount_) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to repay|
|`amount_`|`uint256`|The amount to repay|


### burn

Burn function is only callable by the policy


```solidity
function burn(uint256 amountToBurn, IERC20 asset) external returns (uint256 redeemAmount);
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
function completeBurn() external;
```

### cancelBurn


```solidity
function cancelBurn() external;
```

### pendingBurn


```solidity
function pendingBurn(address who) external view returns (PendingBurn memory);
```

### setAsset

Set asset configuration


```solidity
function setAsset(IERC20 asset, uint256 price, uint256 redeemFee, uint256 supplyCap) external;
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
function disableAsset(IERC20 asset) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset to pause|


### enableAsset

Enable an asset


```solidity
function enableAsset(IERC20 asset) external;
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


## Events
### AssetSet
The Asset Set Event


```solidity
event AssetSet(IERC20 asset, uint256 price, uint256 redeemFee, uint256 supplyCap);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|
|`price`|`uint256`|The price of the asset|
|`redeemFee`|`uint256`|The redeem fee of the asset|
|`supplyCap`|`uint256`|The supply cap of the asset|

### AssetSupplyCapSet
The Asset Supply Cap Set Event


```solidity
event AssetSupplyCapSet(IERC20 asset, uint256 supplyCap);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|
|`supplyCap`|`uint256`|The supply cap of the asset|

### AssetPaused
The Asset Paused Event


```solidity
event AssetPaused(IERC20 asset);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|

### AssetUnpaused
The Asset Unpaused Event


```solidity
event AssetUnpaused(IERC20 asset);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|

### Borrowed
The Borrowed Event


```solidity
event Borrowed(IERC20 asset, address destination, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|
|`destination`|`address`|The destination of the borrowed assets|
|`amount`|`uint256`|The amount of the borrowed assets|

### Repaid
The Repaid Event


```solidity
event Repaid(IERC20 asset, address destination, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|
|`destination`|`address`|The destination of the repaid assets|
|`amount`|`uint256`|The amount of the repaid assets|

### Burned
The Burned Event


```solidity
event Burned(IERC20 asset, address destination, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|
|`destination`|`address`|The destination of the burned assets|
|`amount`|`uint256`|The amount of the burned assets|

### Minted
The Minted Event


```solidity
event Minted(IERC20 asset, address destination, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC20`|The asset|
|`destination`|`address`|The destination of the minted assets|
|`amount`|`uint256`|The amount of the minted assets|

### BurnSubmitted
The Burn Submitted Event


```solidity
event BurnSubmitted(address who, IERC20 asset, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`who`|`address`|The address of the who submitted the burn|
|`asset`|`IERC20`|The asset of the burn|
|`amount`|`uint256`|The amount of the burn|

### BurnCompleted
The Burn Completed Event


```solidity
event BurnCompleted(address who);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`who`|`address`|The address of the who completed the burn|

### BurnCanceled
The Burn Canceled Event


```solidity
event BurnCanceled(address who);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`who`|`address`|The address of the who canceled the burn|

## Structs
### AssetInfo
The Asset Info


```solidity
struct AssetInfo {
    uint256 price;
    uint256 redeemFee;
    uint256 supplied;
    uint256 borrowed;
    uint256 supplyCap;
}
```

### PendingBurn

```solidity
struct PendingBurn {
    IERC20 asset;
    uint256 assetRedeemed;
    uint256 amountBurned;
    uint256 submittedAt;
}
```

