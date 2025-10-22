# Staking4626
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/core/Staking4626.sol)

**Inherits:**
[IStaking4626](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IStaking4626.sol/interface.IStaking4626.md), [OFTProxy](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/oft/OFTProxy.sol/abstract.OFTProxy.md), ReentrancyGuard, [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

ERC-4626 compliant staking vault that automatically compounds rewards


## State Variables
### staking

```solidity
IAppStaking public staking
```


### tokenId

```solidity
uint256 public tokenId
```


### appToken

```solidity
IERC20 public appToken
```


### buyoutPremiumBps
Percentage (in basis points) above the deposit amount used as the buy-out (declared) value.
10% = 1,000 bps.


```solidity
uint256 public buyoutPremiumBps
```


### initialAmount

```solidity
uint256 private initialAmount
```


### unstakingTokenId

```solidity
mapping(uint256 => bool) public unstakingTokenId
```


### rate
The rate of the staking


```solidity
uint256 public rate
```


## Functions
### initialize


```solidity
function initialize(address _staking, address _authority, address _lzEndpoint, address _delegate)
    external
    reinitializer(10);
```

### _checkOwner


```solidity
function _checkOwner() internal view virtual override;
```

### setBuyoutPremiumBps

Set the buyout premium


```solidity
function setBuyoutPremiumBps(uint256 _buyoutPremiumBps) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_buyoutPremiumBps`|`uint256`|The new buyout premium|


### overwriteRate

Overwrite the rate of the staking


```solidity
function overwriteRate(uint256 _rate) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rate`|`uint256`||


### initializePosition

Initialize a new position with an initial amount of assets


```solidity
function initializePosition(uint256 amount) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of assets to initialize the position with|


### harvest

Harvest rewards and compound them into the position


```solidity
function harvest() external onlyExecutor;
```

### recreatePosition

Recreate the position


```solidity
function recreatePosition() external;
```

### deposit

-----------------------------------------------------------------------
IERC4626 actions (custom implementation)
-----------------------------------------------------------------------

Deposit will round down the amount of assets that are converted to shares. To prevent losses consider using
mint instead.


```solidity
function deposit(uint256 assets, address receiver) public override nonReentrant returns (uint256 shares);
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
function mint(uint256 shares, address receiver) public override nonReentrant returns (uint256 assets);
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


### withdraw

Transfer requested amount of underlying tokens from the vault and decrease account's shares balance


```solidity
function withdraw(uint256 assets, address receiver, address owner)
    public
    override
    nonReentrant
    returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`||
|`receiver`|`address`|Account to receive the withdrawn assets|
|`owner`|`address`|Account holding the shares to burn|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares burned|


### redeem

Burn requested shares and transfer corresponding underlying tokens from the vault to the receiver


```solidity
function redeem(uint256 shares, address receiver, address owner)
    public
    override
    nonReentrant
    returns (uint256 assets);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`||
|`receiver`|`address`|Account to receive the withdrawn assets|
|`owner`|`address`|Account holding the shares to burn.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|Amount of assets transferred|


### totalAssets

Total amount of managed assets, cash and borrows


```solidity
function totalAssets() public view override returns (uint256 totalManagedAssets);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`totalManagedAssets`|`uint256`|The total amount of assets|


### previewDeposit

Calculate an amount of shares that would be created by depositing assets


```solidity
function previewDeposit(uint256 assets) public view override returns (uint256);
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
function previewMint(uint256 shares) public view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares to be minted|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|Required amount of assets|


### positionValue

Returns the value of the position in the vault


```solidity
function positionValue() public view returns (uint256 value);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`value`|`uint256`|The value of the position in the vault|


### _withdraw

-----------------------------------------------------------------------
Internal helpers
-----------------------------------------------------------------------

Withdraw assets from the position


```solidity
function _withdraw(uint256 assets, uint256 shares, address receiver, address owner) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets to withdraw|
|`shares`|`uint256`|The amount of shares to burn|
|`receiver`|`address`|The address to send the assets to|
|`owner`|`address`|The address of the owner of the shares|


### _deposit

Deposit assets into the position


```solidity
function _deposit(uint256 assets, uint256 shares, address receiver) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|The amount of assets to deposit|
|`shares`|`uint256`|The amount of shares to mint|
|`receiver`|`address`|The address to mint the shares to|


### _harvest

Harvest rewards and compound them into the position


```solidity
function _harvest() internal;
```

### _increaseAmount

Increase the amount of the position by `amount`


```solidity
function _increaseAmount(uint256 amount) internal returns (uint256 val);
```

### _declaredValue

Computes the declared value given an `amount` of RZR being staked.


```solidity
function _declaredValue(uint256 amount) internal view returns (uint256);
```

### _positionValue


```solidity
function _positionValue() internal view returns (uint256);
```

### asset

Vault's underlying asset


```solidity
function asset() public view override returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The vault's underlying asset|


### convertToShares

Calculate amount of shares corresponding to the requested assets amount


```solidity
function convertToShares(uint256 assets) public view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|Amount of assets to convert|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of shares|


### convertToAssets

Calculate amount of assets corresponding to the requested shares amount


```solidity
function convertToAssets(uint256 shares) public view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares to convert|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of assets|


### maxDeposit

Fetch the maximum amount of assets a user can deposit


```solidity
function maxDeposit(address) public pure override returns (uint256);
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
function maxMint(address) public pure override returns (uint256);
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
function maxWithdraw(address owner) public view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`owner`|`address`|Account holding the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The maximum amount of assets the owner is allowed to withdraw|


### maxRedeem

Fetch the maximum amount of shares a user is allowed to redeem for assets


```solidity
function maxRedeem(address owner) public view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`owner`|`address`|Account holding the shares|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The maximum amount of shares the owner is allowed to redeem|


### previewWithdraw

Calculate the amount of shares that will be burned when withdrawing requested amount of assets


```solidity
function previewWithdraw(uint256 assets) public view override returns (uint256);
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
function previewRedeem(uint256 shares) public view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares redeemed|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|Amount of assets transferred|


### execute


```solidity
function execute(address _to, uint256 _value, bytes calldata _data) external onlyGovernor;
```

### _convertToShares


```solidity
function _convertToShares(uint256 assets, Math.Rounding rounding) internal view returns (uint256);
```

### _convertToAssets


```solidity
function _convertToAssets(uint256 shares, Math.Rounding rounding) internal view returns (uint256);
```

