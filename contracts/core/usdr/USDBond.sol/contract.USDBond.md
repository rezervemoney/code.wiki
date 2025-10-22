# USDBond
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/core/usdr/USDBond.sol)

**Inherits:**
ERC4626Upgradeable, [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

A token that is locked for a period of time


## State Variables
### unlockTime
The time at which the token is unlocked


```solidity
uint256 public unlockTime
```


### maxSupply
The max supply of the token

maxSupply is set to 1e18 by default


```solidity
uint256 public maxSupply
```


## Functions
### initialize

Constructor


```solidity
function initialize(
    address _authority,
    string memory _name,
    string memory _symbol,
    IERC20 _underlying,
    uint256 _unlockTime,
    uint256 _maxSupply
) external initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_name`|`string`|The name of the token|
|`_symbol`|`string`|The symbol of the token|
|`_underlying`|`IERC20`|The underlying token|
|`_unlockTime`|`uint256`|The time at which the token is unlocked|
|`_maxSupply`|`uint256`||


### setMaxSupply

Set the max supply of the token

This function is only callable by the guardian or governor

If the max supply is less than the current max supply, the function is only callable by the guardian or governor

If the max supply is greater than the current max supply, the function is only callable by the governor


```solidity
function setMaxSupply(uint256 _maxSupply) public;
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


### execute

Execute a function

This function is only callable by the governor


```solidity
function execute(address _to, bytes calldata _data) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_to`|`address`|The address of the function to execute|
|`_data`|`bytes`|The data to execute|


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

