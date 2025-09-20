# SelectorAccessControl
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/bb1fa17936eed7f4dc30dbcac67544ccbed10c8e/contracts/periphery/euler/SelectorAccessControl.sol)

**Inherits:**
EVCUtil, AccessControlEnumerableUpgradeable

**Author:**
Euler Labs (https://www.eulerlabs.com/)

A utility contract with the EVC support that allows for access control based on specific selectors.

**Note:**
security-contact: security@euler.xyz


## State Variables
### WILD_CARD
The wildcard for all selectors. A caller with this role can call any function selector.


```solidity
bytes32 public constant WILD_CARD = bytes32(type(uint256).max);
```


## Functions
### constructor

Constructor for SelectorAccessControl


```solidity
constructor(address evc, address admin) EVCUtil(evc);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`evc`|`address`|The address of the Ethereum Vault Connector (EVC)|
|`admin`|`address`|The address to be granted the DEFAULT_ADMIN_ROLE|


### initialize

Initializes the contract, setting up the admin role


```solidity
function initialize(address admin) public initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`admin`|`address`|The address to be granted the DEFAULT_ADMIN_ROLE|


### grantRole

*Grants `role` to `account`.*


```solidity
function grantRole(bytes32 role, address account)
    public
    virtual
    override(AccessControlUpgradeable, IAccessControl)
    onlyEVCAccountOwner;
```

### revokeRole

*Revokes `role` from `account`.*


```solidity
function revokeRole(bytes32 role, address account)
    public
    virtual
    override(AccessControlUpgradeable, IAccessControl)
    onlyEVCAccountOwner;
```

### renounceRole

*Revokes `role` from the calling account.*


```solidity
function renounceRole(bytes32 role, address callerConfirmation)
    public
    virtual
    override(AccessControlUpgradeable, IAccessControl)
    onlyEVCAccountOwner;
```

### _authenticateCaller

Authenticates the caller based on their role and the function selector called

*Checks if the caller has either the wildcard role or the specific role for the current function selector*

*If the caller doesn't have the required role, it reverts with a NotAuthorized error*


```solidity
function _authenticateCaller() internal view virtual;
```

### _msgSender

Retrieves the message sender in the context of the EVC.

*This function returns the account on behalf of which the current operation is being performed, which is
either msg.sender or the account authenticated by the EVC.*


```solidity
function _msgSender() internal view virtual override(EVCUtil, ContextUpgradeable) returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of the message sender.|


