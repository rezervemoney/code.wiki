# USD69Bond
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/5331dd38f5b75feafed48e2010201cb8ba61cfef/contracts/core/USD69Bond.sol)

**Inherits:**
ERC4626, [AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

A token that is locked for a period of time


## State Variables
### unlockTime
The time at which the token is unlocked


```solidity
uint256 public immutable unlockTime;
```


### maxSupply
The max supply of the token

*maxSupply is set to 1e18 by default*


```solidity
uint256 public maxSupply;
```


## Functions
### constructor

Constructor


```solidity
constructor(address _authority, string memory _name, string memory _symbol, IERC20 _underlying, uint256 _unlockTime)
    ERC20(_name, _symbol)
    ERC4626(_underlying);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_name`|`string`|The name of the token|
|`_symbol`|`string`|The symbol of the token|
|`_underlying`|`IERC20`|The underlying token|
|`_unlockTime`|`uint256`|The time at which the token is unlocked|


### setMaxSupply

Set the max supply of the token


```solidity
function setMaxSupply(uint256 _maxSupply) public onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_maxSupply`|`uint256`|The new max supply|


### maxDeposit

Fetch the maximum amount of assets a user can deposit


```solidity
function maxDeposit(address) public view override returns (uint256);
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
function maxMint(address) public view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The max amount of shares the account can mint|


### redeem

Burn requested shares and transfer corresponding underlying tokens from the vault to the receiver


```solidity
function redeem(uint256 shares, address receiver, address owner) public override returns (uint256 assets);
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


### withdraw

Transfer requested amount of underlying tokens from the vault and decrease account's shares balance


```solidity
function withdraw(uint256 assets, address receiver, address owner) public override returns (uint256 shares);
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


### previewRedeem

Calculate the amount of assets that will be transferred when redeeming requested amount of shares


```solidity
function previewRedeem(uint256 shares) public view override returns (uint256 assets);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares redeemed|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|Amount of assets transferred|


### previewWithdraw

Calculate the amount of shares that will be burned when withdrawing requested amount of assets


```solidity
function previewWithdraw(uint256 assets) public view override returns (uint256 shares);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`assets`|`uint256`|Amount of assets withdrawn|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`|Amount of shares burned|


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


## Events
### MaxSupplySet
Event emitted when the max supply is set


```solidity
event MaxSupplySet(uint256 maxSupply);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`maxSupply`|`uint256`|The new max supply|

## Errors
### MaxSupplyExceeded
Error emitted when the max supply is exceeded


```solidity
error MaxSupplyExceeded(uint256 totalAssets, uint256 maxSupply);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`totalAssets`|`uint256`|The total assets|
|`maxSupply`|`uint256`|The max supply|

