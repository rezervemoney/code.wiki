# sRZR
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/core/sRZR.sol)

**Inherits:**
ERC20Permit, [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## State Variables
### stakingContract
The staking contract


```solidity
address public stakingContract
```


## Functions
### onlyStakingContract

Modifier to check if the caller is the staking contract

This modifier is only callable by the staking contract


```solidity
modifier onlyStakingContract() ;
```

### constructor

Constructor

This function is only callable once


```solidity
constructor(address _authority) ERC20("Staked RZR", "sRZR") ERC20Permit("Staked RZR");
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The address of the authority contract|


### setStakingContract

Set the staking contract

This function is only callable by the governor


```solidity
function setStakingContract(address _stakingContract) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_stakingContract`|`address`|The address of the staking contract|


### mint

Mint function is only callable by the staking contract

This function is only callable by the staking contract


```solidity
function mint(address to, uint256 amount) external onlyStakingContract;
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
function burn(address from, uint256 amount) external onlyStakingContract;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`from`|`address`|The address of the sender|
|`amount`|`uint256`|The amount of tokens to burn|


### transfer

Transfer function is not allowed

This function is not allowed


```solidity
function transfer(address to, uint256 value) public override returns (bool);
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
function transferFrom(address from, address to, uint256 value) public override returns (bool);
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


### _onlyStakingContract


```solidity
function _onlyStakingContract() internal view;
```

## Events
### StakingContractUpdated
Event emitted when the staking contract is updated


```solidity
event StakingContractUpdated(address stakingContract);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`stakingContract`|`address`|The new staking contract|

