# WhitelistedHook
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/periphery/euler/WhitelistedHook.sol)

**Inherits:**
[BaseHookTarget](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/euler/BaseHookTarget.sol/abstract.BaseHookTarget.md), [SelectorAccessControl](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/euler/SelectorAccessControl.sol/abstract.SelectorAccessControl.md)

**Author:**
Euler Labs (https://www.eulerlabs.com/)

Hook target contract that allows specific functions on the vault to be called only by authorized callers.

**Note:**
security-contact: security@euler.xyz


## State Variables
### PRIVILEGED_ACCOUNT_ROLE
The role for privileged accounts that can bypass the Keyring credential check


```solidity
bytes32 public constant PRIVILEGED_ACCOUNT_ROLE = keccak256("PRIVILEGED_ACCOUNT_ROLE")
```


### loyaltyList
The loyalty list contract used for credential checking


```solidity
ILoyaltyList public immutable loyaltyList
```


## Functions
### constructor

Initializes the WhitelistedHook contract


```solidity
constructor(address _evc, address _admin, address _eVaultFactory, address _loyaltyList)
    BaseHookTarget(_eVaultFactory)
    SelectorAccessControl(_evc, _admin);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_evc`|`address`|The address of the EVC.|
|`_admin`|`address`|The address to be granted the DEFAULT_ADMIN_ROLE.|
|`_eVaultFactory`|`address`|The address of the EVault factory.|
|`_loyaltyList`|`address`||


### fallback

Fallback function to revert if the address is not whitelisted to call the selector.


```solidity
fallback() external;
```

### deposit

Intercepts EVault deposit operations to authenticate the caller and the receiver


```solidity
function deposit(uint256, address receiver) external view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`receiver`|`address`|The address that will receive shares|


### mint

Intercepts EVault mint operations to authenticate the caller and the receiver


```solidity
function mint(uint256, address receiver) external view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`receiver`|`address`|The address that will receive shares|


### withdraw

Intercepts EVault withdraw operations to authenticate the caller and the owner


```solidity
function withdraw(uint256, address, address owner) external view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`<none>`|`address`||
|`owner`|`address`|The address whose balance will change|


### redeem

Intercepts EVault redeem operations to authenticate the caller and the owner


```solidity
function redeem(uint256, address, address owner) external view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`<none>`|`address`||
|`owner`|`address`|The address whose balance will change|


### skim

Intercepts EVault skim operations to authenticate the caller and the receiver


```solidity
function skim(uint256, address receiver) external view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`receiver`|`address`|The address that will receive shares|


### borrow

Intercepts EVault borrow operations to authenticate the caller and the receiver


```solidity
function borrow(uint256, address receiver) external view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`receiver`|`address`|The address that will receive borrowed assets|


### repay

Intercepts EVault repay operations to authenticate the caller and the receiver


```solidity
function repay(uint256, address receiver) external view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`receiver`|`address`|The address that will receive the repaid assets|


### repayWithShares

Intercepts EVault repayWithShares operations to authenticate the caller and the receiver


```solidity
function repayWithShares(uint256, address receiver) external view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`receiver`|`address`|The address that will receive the repaid assets|


### pullDebt

Intercepts EVault pullDebt operations to authenticate the caller and the from address


```solidity
function pullDebt(uint256, address from) external view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||
|`from`|`address`|The address from which debt is being pulled|


### checkCredential

Checks if the EVC owner of the account has valid Keyring credential

If the EVC owner is not registered yet, the account is assumed to be the owner


```solidity
function checkCredential(address account) public view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check credential for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the EVC owner of the account has valid Keyring credential|


### checkKeyringCredentialOrWildCard

Checks if the EVC owner of the account has a valid Keyring credential or the account has the wildcard
role

For the Keyring credential, if the EVC owner is not registered yet, the account is assumed to be the owner


```solidity
function checkKeyringCredentialOrWildCard(address account) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check credential or wildcard role for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the EVC owner of the account has a valid Keyring credential or the account has the wildcard role|


### _authenticateCallerAndAccount

Authenticates both the caller and the specified account for access control

This function checks if either the caller or the account owner are authorized to call the function


```solidity
function _authenticateCallerAndAccount(address account) internal view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The account to be authenticated|


### _msgSender

Retrieves the message sender in the context of the EVC or calling vault.

If the caller is a vault deployed by the recognized EVault factory, this function extracts the real
caller address from the calldata. Otherwise, this function returns the account on behalf of which the current
operation is being performed, which is either msg.sender or the account authenticated by the EVC.


```solidity
function _msgSender() internal view virtual override(BaseHookTarget, SelectorAccessControl) returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of the message sender.|


