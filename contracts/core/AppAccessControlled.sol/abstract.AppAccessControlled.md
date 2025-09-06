# AppAccessControlled
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/cdbb7f18fee48a117d03fc86c201100b056b7001/contracts/core/AppAccessControlled.sol)

**Inherits:**
Initializable

This contract is used to control access to the App contract


## State Variables
### authority
The authority contract


```solidity
IAppAuthority public authority;
```


## Functions
### __AppAccessControlled_init

Initializes the AppAccessControlled contract

*This function is only callable once*


```solidity
function __AppAccessControlled_init(address _authority) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The address of the authority contract|


### onlyGovernor

Modifier to check if the caller is a governor

*This modifier is only callable by the governor*


```solidity
modifier onlyGovernor();
```

### onlyGuardianOrGovernor

Modifier to check if the caller is a guardian or governor

*This modifier is only callable by the guardian or governor*


```solidity
modifier onlyGuardianOrGovernor();
```

### onlyReserveManager

Modifier to check if the caller is a reserve manager

*This modifier is only callable by the reserve manager*


```solidity
modifier onlyReserveManager();
```

### onlyReserveDepositor

Modifier to check if the caller is a reserve depositor

*This modifier is only callable by the reserve depositor*


```solidity
modifier onlyReserveDepositor();
```

### onlyGuardian

Modifier to check if the caller is a guardian

*This modifier is only callable by the guardian*


```solidity
modifier onlyGuardian();
```

### onlyPolicy

Modifier to check if the caller is a policy

*This modifier is only callable by the policy*


```solidity
modifier onlyPolicy();
```

### onlyTreasury

Modifier to check if the caller is the treasury

*This modifier is only callable by the treasury*


```solidity
modifier onlyTreasury();
```

### onlyExecutor

Modifier to check if the caller is an executor

*This modifier is only callable by the executor*


```solidity
modifier onlyExecutor();
```

### onlyBondManager

Modifier to check if the caller is a bond manager

*This modifier is only callable by the bond manager*


```solidity
modifier onlyBondManager();
```

### onlyBridge

Modifier to check if the caller is a bridge

*This modifier is only callable by the bridge*


```solidity
modifier onlyBridge();
```

### onlyBridgeOrGovernor

Modifier to check if the caller is a bridge

*This modifier is only callable by the bridge*


```solidity
modifier onlyBridgeOrGovernor();
```

### whenNotPaused

Modifier to check if the contract is not paused

*This modifier is only callable if the contract is not paused*


```solidity
modifier whenNotPaused();
```

### setAuthority

Sets the authority for the contract

*This function is only callable by the governor*


```solidity
function setAuthority(IAppAuthority _newAuthority) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newAuthority`|`IAppAuthority`|The address of the new authority|


### _setAuthority

Sets the authority for the contract

*This function is only callable by the governor*


```solidity
function _setAuthority(IAppAuthority _newAuthority) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newAuthority`|`IAppAuthority`|The address of the new authority|


### setFeeMProjectId

Sets the project ID for the fee registry

*This function is only callable by the governor*


```solidity
function setFeeMProjectId(address registry, uint256 projectID) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`registry`|`address`|The address of the fee registry|
|`projectID`|`uint256`|The project ID to set|


### _ensureUnpaused


```solidity
function _ensureUnpaused() internal view;
```

## Events
### AuthorityUpdated
Event emitted when the authority is updated


```solidity
event AuthorityUpdated(IAppAuthority indexed authority);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`authority`|`IAppAuthority`|The new authority|

