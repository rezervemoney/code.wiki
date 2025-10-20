# ISpectraPrincipalToken
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/interfaces/ISpectraPrincipalToken.sol)

**Inherits:**
IERC20


## Functions
### initialize


```solidity
function initialize(address _ibt, uint256 _duration, address initialAuthority) external;
```

### pause

Toggle Pause

Should only be called in extraordinary situations by the admin of the contract


```solidity
function pause() external;
```

### unPause

Toggle UnPause

Should only be called in extraordinary situations by the admin of the contract


```solidity
function unPause() external;
```

### deposit

Deposits amount of assets in the PT vault


```solidity
function deposit(uint256 assets, address receiver) external returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets being deposited|
|`receiver`|`address`|The receiver address of the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares minted (same amount for PT & yt)|


### deposit

Deposits amount of assets in the PT vault


```solidity
function deposit(uint256 assets, address ptReceiver, address ytReceiver) external returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets being deposited|
|`ptReceiver`|`address`|The receiver address of the PTs|
|`ytReceiver`|`address`|the receiver address of the YTs|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares minted (same amount for PT & yt)|


### deposit

Deposits amount of assets with a lower bound on shares received


```solidity
function deposit(uint256 assets, address ptReceiver, address ytReceiver, uint256 minShares)
    external
    returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets being deposited|
|`ptReceiver`|`address`|The receiver address of the PTs|
|`ytReceiver`|`address`|The receiver address of the YTs|
|`minShares`|`uint256`|The minimum allowed shares from this deposit|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares actually minted to the receiver|


### depositIBT

Same as normal deposit but with IBTs


```solidity
function depositIBT(uint256 ibts, address receiver) external returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`ibts`|`uint256`|The amount of IBT being deposited|
|`receiver`|`address`|The receiver address of the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares minted to the receiver|


### depositIBT

Same as normal deposit but with IBTs


```solidity
function depositIBT(uint256 ibts, address ptReceiver, address ytReceiver) external returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`ibts`|`uint256`|The amount of IBT being deposited|
|`ptReceiver`|`address`|The receiver address of the PTs|
|`ytReceiver`|`address`|the receiver address of the YTs|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares minted to the receiver|


### depositIBT

Same as normal deposit but with IBTs


```solidity
function depositIBT(uint256 ibts, address ptReceiver, address ytReceiver, uint256 minShares)
    external
    returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`ibts`|`uint256`|The amount of IBT being deposited|
|`ptReceiver`|`address`|The receiver address of the PTs|
|`ytReceiver`|`address`|The receiver address of the YTs|
|`minShares`|`uint256`|The minimum allowed shares from this deposit|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares minted to the receiver|


### redeem

Burns owner's shares (PTs and YTs before expiry, PTs after expiry)
and sends assets to receiver


```solidity
function redeem(uint256 shares, address receiver, address owner) external returns (uint256 assets);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares to burn|
|`receiver`|`address`|The address that will receive the assets|
|`owner`|`address`|The owner of the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The actual amount of assets received for burning the shares|


### redeem

Burns owner's shares (PTs and YTs before expiry, PTs after expiry)
and sends assets to receiver


```solidity
function redeem(uint256 shares, address receiver, address owner, uint256 minAssets)
    external
    returns (uint256 assets);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares to burn|
|`receiver`|`address`|The address that will receive the assets|
|`owner`|`address`|The owner of the shares|
|`minAssets`|`uint256`|The minimum assets that should be returned to user|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The actual amount of assets received for burning the shares|


### redeemForIBT

Burns owner's shares (PTs and YTs before expiry, PTs after expiry)
and sends IBTs to receiver


```solidity
function redeemForIBT(uint256 shares, address receiver, address owner) external returns (uint256 ibts);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares to burn|
|`receiver`|`address`|The address that will receive the IBTs|
|`owner`|`address`|The owner of the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`ibts`|`uint256`|The actual amount of IBT received for burning the shares|


### redeemForIBT

Burns owner's shares (PTs and YTs before expiry, PTs after expiry)
and sends IBTs to receiver


```solidity
function redeemForIBT(uint256 shares, address receiver, address owner, uint256 minIbts)
    external
    returns (uint256 ibts);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares to burn|
|`receiver`|`address`|The address that will receive the IBTs|
|`owner`|`address`|The owner of the shares|
|`minIbts`|`uint256`|The minimum IBTs that should be returned to user|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`ibts`|`uint256`|The actual amount of IBT received for burning the shares|


### withdraw

Burns owner's shares (before expiry : PTs and YTs) and sends assets to receiver


```solidity
function withdraw(uint256 assets, address receiver, address owner) external returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets to be received|
|`receiver`|`address`|The address that will receive the assets|
|`owner`|`address`|The owner of the shares (PTs and YTs)|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The actual amount of shares burnt for receiving the assets|


### withdraw

Burns owner's shares (before expiry : PTs and YTs) and sends assets to receiver


```solidity
function withdraw(uint256 assets, address receiver, address owner, uint256 maxShares)
    external
    returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets to be received|
|`receiver`|`address`|The address that will receive the assets|
|`owner`|`address`|The owner of the shares (PTs and YTs)|
|`maxShares`|`uint256`|The maximum shares allowed to be burnt|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The actual amount of shares burnt for receiving the assets|


### withdrawIBT

Burns owner's shares (before expiry : PTs and YTs) and sends IBTs to receiver


```solidity
function withdrawIBT(uint256 ibts, address receiver, address owner) external returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`ibts`|`uint256`|The amount of IBT to be received|
|`receiver`|`address`|The address that will receive the IBTs|
|`owner`|`address`|The owner of the shares (PTs and YTs)|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The actual amount of shares burnt for receiving the IBTs|


### withdrawIBT

Burns owner's shares (before expiry : PTs and YTs) and sends IBTs to receiver


```solidity
function withdrawIBT(uint256 ibts, address receiver, address owner, uint256 maxShares)
    external
    returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`ibts`|`uint256`|The amount of IBT to be received|
|`receiver`|`address`|The address that will receive the IBTs|
|`owner`|`address`|The owner of the shares (PTs and YTs)|
|`maxShares`|`uint256`|The maximum shares allowed to be burnt|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The actual amount of shares burnt for receiving the IBTs|


### updateYield

Updates _user's yield since last update


```solidity
function updateYield(address _user) external returns (uint256 updatedUserYieldInIBT);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|The user whose yield will be updated|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`updatedUserYieldInIBT`|`uint256`|The unclaimed yield of the user in IBT (not just the updated yield)|


### claimYield

Claims caller's unclaimed yield in asset


```solidity
function claimYield(address _receiver, uint256 _minAssets) external returns (uint256 yieldInAsset);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_receiver`|`address`|The receiver of yield|
|`_minAssets`|`uint256`|The minimum amount of assets that should be received|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`yieldInAsset`|`uint256`|The amount of yield claimed in asset|


### claimYieldInIBT

Claims caller's unclaimed yield in IBT


```solidity
function claimYieldInIBT(address _receiver, uint256 _minIBT) external returns (uint256 yieldInIBT);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_receiver`|`address`|The receiver of yield|
|`_minIBT`|`uint256`|The minimum amount of IBT that should be received|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`yieldInIBT`|`uint256`|The amount of yield claimed in IBT|


### claimFees

Claims the collected ibt fees and redeems them to the fee collector


```solidity
function claimFees(uint256 _minAssets) external returns (uint256 assets);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_minAssets`|`uint256`|The minimum amount of assets that should be received|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets sent to the fee collector|


### beforeYtTransfer

Updates yield of both sender and receiver of YTs


```solidity
function beforeYtTransfer(address _from, address _to) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_from`|`address`|the sender of YTs|
|`_to`|`address`|the receiver of YTs|


### claimRewards

Call the claimRewards function of the rewards contract


```solidity
function claimRewards(bytes memory data) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`data`|`bytes`|The optional data to be passed to the rewards contract|


### storeRatesAtExpiry

Stores PT and IBT rates at expiry. Ideally, it should be called the day of expiry


```solidity
function storeRatesAtExpiry() external;
```

### setRewardsProxy

Set a new Rewards Proxy


```solidity
function setRewardsProxy(address _rewardsProxy) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rewardsProxy`|`address`|The address of the new reward proxy|


### previewDeposit

Returns the amount of shares minted for the theorical deposited amount of assets


```solidity
function previewDeposit(uint256 assets) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets deposited|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of shares minted|


### previewDepositIBT

Returns the amount of shares minted for the theorical deposited amount of IBT


```solidity
function previewDepositIBT(uint256 ibts) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`ibts`|`uint256`|The amount of IBT deposited|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of shares minted|


### maxDeposit

Returns the maximum amount of the underlying asset that can be deposited into the Vault for the receiver,
through a deposit call.


```solidity
function maxDeposit(address receiver) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`receiver`|`address`|The receiver of the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The maximum amount of assets that can be deposited|


### previewWithdraw

Returns the theorical amount of shares that need to be burnt to receive assets of underlying


```solidity
function previewWithdraw(uint256 assets) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets to receive|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of shares burnt|


### previewWithdrawIBT

Returns the theorical amount of shares that need to be burnt to receive amount of IBT


```solidity
function previewWithdrawIBT(uint256 ibts) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`ibts`|`uint256`|The amount of IBT to receive|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of shares burnt|


### maxWithdraw

Returns the maximum amount of the underlying asset that can be withdrawn from the owner balance in the
Vault, through a withdraw call.


```solidity
function maxWithdraw(address owner) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`owner`|`address`|The owner of the Vault shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The maximum amount of assets that can be withdrawn|


### maxWithdrawIBT

Returns the maximum amount of the IBT that can be withdrawn from the owner balance in the
Vault, through a withdraw call.


```solidity
function maxWithdrawIBT(address owner) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`owner`|`address`|The owner of the Vault shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The maximum amount of IBT that can be withdrawn|


### previewRedeem

Returns the amount of assets received for the theorical amount of burnt shares


```solidity
function previewRedeem(uint256 shares) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares to burn|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of assets received|


### previewRedeemForIBT

Returns the amount of IBT received for the theorical amount of burnt shares


```solidity
function previewRedeemForIBT(uint256 shares) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|The amount of shares to burn|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of IBT received|


### maxRedeem

Returns the maximum amount of Vault shares that can be redeemed by the owner

This function behaves differently before and after expiry. Before expiry an equal amount of PT and YT
needs to be burnt, while after expiry only PTs are burnt.


```solidity
function maxRedeem(address owner) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`owner`|`address`|The owner of the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The maximum amount of shares that can be redeemed|


### totalAssets

Returns the total amount of the underlying asset that is owned by the Vault in the form of IBT.


```solidity
function totalAssets() external view returns (uint256);
```

### convertToPrincipal

Converts an underlying amount in principal. Equivalent to ERC-4626's convertToShares method.


```solidity
function convertToPrincipal(uint256 underlyingAmount) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`underlyingAmount`|`uint256`|The amount of underlying (or assets) to convert|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The resulting amount of principal (or shares)|


### convertToUnderlying

Converts a principal amount in underlying. Equivalent to ERC-4626's convertToAssets method.


```solidity
function convertToUnderlying(uint256 principalAmount) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`principalAmount`|`uint256`|The amount of principal (or shares) to convert|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The resulting amount of underlying (or assets)|


### paused

Returns whether or not the contract is paused.


```solidity
function paused() external view returns (bool);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|true if the contract is paused, and false otherwise|


### maturity

Returns the unix timestamp (uint256) at which the PT contract expires


```solidity
function maturity() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The unix timestamp (uint256) when PTs become redeemable|


### getDuration

Returns the duration of the PT contract


```solidity
function getDuration() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The duration (in s) to expiry/maturity of the PT contract|


### underlying

Returns the address of the underlying token (or asset). Equivalent to ERC-4626's asset method.


```solidity
function underlying() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of the underlying token (or asset)|


### getIBT

Returns the IBT address of the PT contract


```solidity
function getIBT() external view returns (address ibt);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`ibt`|`address`|The address of the IBT|


### getYT

Returns the yt address of the PT contract


```solidity
function getYT() external view returns (address yt);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`yt`|`address`|The address of the yt|


### getIBTRate

Returns the current ibtRate


```solidity
function getIBTRate() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The current ibtRate|


### getPTRate

Returns the current ptRate


```solidity
function getPTRate() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The current ptRate|


### getIBTUnit

Returns 1 unit of IBT


```solidity
function getIBTUnit() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The IBT unit|


### getUnclaimedFeesInIBT

Get the unclaimed fees in IBT


```solidity
function getUnclaimedFeesInIBT() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The unclaimed fees in IBT|


### getTotalFeesInIBT

Get the total collected fees in IBT (claimed and unclaimed)


```solidity
function getTotalFeesInIBT() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The total fees in IBT|


### getTokenizationFee

Get the tokenization fee of the PT


```solidity
function getTokenizationFee() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The tokenization fee|


### getCurrentYieldOfUserInIBT

Get the current IBT yield of the user


```solidity
function getCurrentYieldOfUserInIBT(address _user) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|The address of the user to get the current yield from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The yield of the user in IBT|


## Errors
### InvalidDecimals

```solidity
error InvalidDecimals();
```

### BeaconNotSet

```solidity
error BeaconNotSet();
```

### PTExpired

```solidity
error PTExpired();
```

### PTNotExpired

```solidity
error PTNotExpired();
```

### RateError

```solidity
error RateError();
```

### AddressError

```solidity
error AddressError();
```

### UnauthorizedCaller

```solidity
error UnauthorizedCaller();
```

### RatesAtExpiryAlreadyStored

```solidity
error RatesAtExpiryAlreadyStored();
```

### ERC5143SlippageProtectionFailed

```solidity
error ERC5143SlippageProtectionFailed();
```

### InsufficientBalance

```solidity
error InsufficientBalance();
```

### FlashLoanExceedsMaxAmount

```solidity
error FlashLoanExceedsMaxAmount();
```

### FlashLoanCallbackFailed

```solidity
error FlashLoanCallbackFailed();
```

### NoRewardsProxy

```solidity
error NoRewardsProxy();
```

### ClaimRewardsFailed

```solidity
error ClaimRewardsFailed();
```

