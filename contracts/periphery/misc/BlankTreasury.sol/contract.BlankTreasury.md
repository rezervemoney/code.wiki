# BlankTreasury
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/periphery/misc/BlankTreasury.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## Functions
### constructor


```solidity
constructor() ;
```

### receive


```solidity
receive() external payable;
```

### initialize

Initializes the contract


```solidity
function initialize(address _authority) external initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The address of the authority contract|


### refundEth

Refunds the ETH to the given address


```solidity
function refundEth(address to) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`to`|`address`|The address to refund the ETH to|


### refundToken

Refunds the token to the given address


```solidity
function refundToken(address token, address to) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The token to refund|
|`to`|`address`|The address to refund the token to|


### execute

Executes a call to the given address


```solidity
function execute(address to, bytes calldata data) external payable onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`to`|`address`|The address to execute the call to|
|`data`|`bytes`|The data to execute the call with|


### _purge

Purges the given token


```solidity
function _purge(address token, address to) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The token to purge|
|`to`|`address`||


