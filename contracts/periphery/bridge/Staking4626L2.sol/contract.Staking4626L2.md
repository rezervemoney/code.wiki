# Staking4626L2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/periphery/bridge/Staking4626L2.sol)

**Inherits:**
[IStaking4626L2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IStaking4626L2.sol/interface.IStaking4626L2.md), [OFTProxy](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/oft/OFTProxy.sol/abstract.OFTProxy.md), [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## State Variables
### rate
The rate of the staking


```solidity
uint256 public rate
```


### depositFee
The deposit fee


```solidity
uint256 public depositFee
```


### underlying
The underlying token

This is the token that is being staked


```solidity
IERC20 public underlying
```


### totalFeesCollected
Total fees collected from deposits


```solidity
uint256 public totalFeesCollected
```


### lastRateUpdated
The last time the rate was updated


```solidity
uint256 public lastRateUpdated
```


## Functions
### initialize

Initialize the staking contract


```solidity
function initialize(address _authority, address _lzEndpoint, address _delegate, address _underlying)
    external
    reinitializer(11);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The address of the authority contract|
|`_lzEndpoint`|`address`|The address of the LayerZero endpoint|
|`_delegate`|`address`|The address of the delegate contract|
|`_underlying`|`address`|The underlying token of the staking|


### receive


```solidity
receive() external payable;
```

### _checkOwner


```solidity
function _checkOwner() internal view virtual override;
```

### setRate

Set the rate of the staking


```solidity
function setRate(uint256 _rate) external onlyBridgeOrGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rate`|`uint256`|The new rate of the staking|


### setDepositFee

Set the deposit fee


```solidity
function setDepositFee(uint256 _depositFee) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_depositFee`|`uint256`|The new deposit fee|


### convertToAssets

Calculate amount of assets corresponding to the requested shares amount


```solidity
function convertToAssets(uint256 shares) public view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares to convert|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of assets|


### convertToShares

Calculate amount of shares corresponding to the requested assets amount


```solidity
function convertToShares(uint256 assets) public view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|Amount of assets to convert|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of shares|


### maxDeposit

Fetch the maximum amount of assets a user can deposit


```solidity
function maxDeposit(address) external pure returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The max amount of assets the account can deposit|


### maxMint

Fetch the maximum amount of shares a user can mint


```solidity
function maxMint(address) external pure returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The max amount of shares the account can mint|


### maxWithdraw

Fetch the maximum amount of assets a user is allowed to withdraw


```solidity
function maxWithdraw(address) external pure returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The maximum amount of assets the owner is allowed to withdraw|


### maxRedeem

Fetch the maximum amount of shares a user is allowed to redeem for assets


```solidity
function maxRedeem(address) external pure returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The maximum amount of shares the owner is allowed to redeem|


### asset

Vault's underlying asset


```solidity
function asset() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The vault's underlying asset|


### previewDeposit

Calculate an amount of shares that would be created by depositing assets


```solidity
function previewDeposit(uint256 assets) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|Amount of assets deposited|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|Amount of shares received|


### previewMint

Calculate an amount of assets that would be required to mint requested amount of shares


```solidity
function previewMint(uint256 shares) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares to be minted|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|Required amount of assets|


### previewWithdraw

Calculate the amount of shares that will be burned when withdrawing requested amount of assets


```solidity
function previewWithdraw(uint256 assets) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|Amount of assets withdrawn|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|Amount of shares burned|


### previewRedeem

Calculate the amount of assets that will be transferred when redeeming requested amount of shares


```solidity
function previewRedeem(uint256 shares) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares redeemed|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|Amount of assets transferred|


### deposit

Transfer requested amount of underlying tokens from sender to the vault pool in return for shares

Deposit will round down the amount of assets that are converted to shares. To prevent losses consider using
mint instead.


```solidity
function deposit(uint256 assets, address receiver) external returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`||
|`receiver`|`address`|An account to receive the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares minted|


### mint

Transfer underlying tokens from sender to the vault pool in return for requested amount of shares


```solidity
function mint(uint256 shares, address receiver) external returns (uint256 assets);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`||
|`receiver`|`address`|An account to receive the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|Amount of assets deposited|


### _processDeposit

Internal function to process deposits and mints


```solidity
function _processDeposit(address caller, address receiver, uint256 assets, uint256 shares, uint256 feeAmount)
    internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`caller`|`address`|The address calling the function|
|`receiver`|`address`|The address to receive the shares|
|`assets`|`uint256`|The amount of assets transferred|
|`shares`|`uint256`|The amount of shares to mint|
|`feeAmount`|`uint256`|The fee amount collected|


### withdraw

Transfer requested amount of underlying tokens from the vault and decrease account's shares balance


```solidity
function withdraw(uint256, address, address) external pure returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`<none>`|`address`||
|`<none>`|`address`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|Amount of shares burned|


### redeem

Burn requested shares and transfer corresponding underlying tokens from the vault to the receiver


```solidity
function redeem(uint256, address, address) external pure returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`<none>`|`address`||
|`<none>`|`address`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|Amount of assets transferred|


### totalAssets

Total amount of managed assets, cash and borrows


```solidity
function totalAssets() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The total amount of assets|


### _debit


```solidity
function _debit(address _from, uint256 _amountLD, uint256 _minAmountLD, uint32 _dstEid)
    internal
    virtual
    override
    returns (uint256 amountSentLD, uint256 amountReceivedLD);
```

### _credit


```solidity
function _credit(
    address _to,
    uint256 _amountLD,
    uint32 /*_srcEid*/
)
    internal
    virtual
    override
    returns (uint256 amountReceivedLD);
```

