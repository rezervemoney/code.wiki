# USDR
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/core/usdr/USDr.sol)

**Inherits:**
ERC20Permit, [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), [IApp](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IApp.sol/interface.IApp.md)

USDR is a stablecoin that is used to lock debt for the Rezerve.money protocol


## Functions
### constructor

Constructor

This function is only callable once


```solidity
constructor(address _authority) ERC20("Rezerve.money USD", "USDR") ERC20Permit("Rezerve.money USD");
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The address of the authority|


### mint

Mint function is only callable by the policy

This function is only callable by the policy


```solidity
function mint(address account_, uint256 amount_) external override onlyPolicy whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account_`|`address`|The address of the recipient|
|`amount_`|`uint256`|The amount of tokens to mint|


### burn

Burn function is only callable by the policy

This function is only callable by the policy


```solidity
function burn(uint256 amount) external override onlyPolicy whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of tokens to burn|


### _update

Transfers a `value` amount of tokens from `from` to `to`, or alternatively mints (or burns) if `from`
(or `to`) is the zero address. All customizations to transfers, mints, and burns should be done by overriding
this function.
Emits a {Transfer} event.


```solidity
function _update(address from, address to, uint256 value) internal override;
```

