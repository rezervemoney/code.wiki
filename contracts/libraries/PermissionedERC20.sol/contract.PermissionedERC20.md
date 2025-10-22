# PermissionedERC20
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/libraries/PermissionedERC20.sol)

**Inherits:**
ERC20Votes, [IPermissionedERC20](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IPermissionedERC20.sol/interface.IPermissionedERC20.md)


## State Variables
### __decimals

```solidity
uint8 private immutable __decimals
```


### permissionedContract
The staking contract


```solidity
address public permissionedContract
```


## Functions
### onlyPermissionedContract

Modifier to check if the caller is the staking contract

This modifier is only callable by the staking contract


```solidity
modifier onlyPermissionedContract() ;
```

### constructor

Constructor

This function is only callable once


```solidity
constructor(string memory _name, string memory _symbol, uint8 _decimals, address _permissionedContract)
    ERC20(_name, _symbol)
    EIP712(_name, "1");
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_name`|`string`|The name of the token|
|`_symbol`|`string`|The symbol of the token|
|`_decimals`|`uint8`||
|`_permissionedContract`|`address`||


### decimals

Get the decimals of the token


```solidity
function decimals() public view override returns (uint8);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint8`|The decimals of the token|


### mint

Mint function is only callable by the staking contract

This function is only callable by the staking contract


```solidity
function mint(address to, uint256 amount) external onlyPermissionedContract;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`to`|`address`|The address of the recipient|
|`amount`|`uint256`|The amount of tokens to mint|


### burn

Burn function is not allowed

This function is not allowed


```solidity
function burn(address from, uint256 amount) external onlyPermissionedContract;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`from`|`address`|The address of the sender|
|`amount`|`uint256`|The amount of tokens to burn|


### transferPermissioned

Transfer function is only callable by the staking contract

This function is only callable by the staking contract


```solidity
function transferPermissioned(address from, address to, uint256 amount) external onlyPermissionedContract;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`from`|`address`|The address of the sender|
|`to`|`address`|The address of the recipient|
|`amount`|`uint256`|The amount of tokens to transfer|


### transfer

Transfer function is not allowed

This function is not allowed


```solidity
function transfer(address to, uint256 value) public override(ERC20, IERC20) returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`to`|`address`|The address of the recipient|
|`value`|`uint256`|The amount of tokens to transfer|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the transfer is successful, false otherwise|


### transferFrom

Transfer function is not allowed

This function is not allowed


```solidity
function transferFrom(address from, address to, uint256 value) public override(ERC20, IERC20) returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`from`|`address`|The address of the sender|
|`to`|`address`|The address of the recipient|
|`value`|`uint256`|The amount of tokens to transfer|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the transfer is successful, false otherwise|


### _onlyPermissionedContract


```solidity
function _onlyPermissionedContract() internal view;
```

## Events
### PermissionedContractUpdated
Event emitted when the permissioned contract is updated


```solidity
event PermissionedContractUpdated(address permissionedContract);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`permissionedContract`|`address`|The new permissioned contract|

