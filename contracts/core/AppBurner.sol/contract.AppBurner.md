# AppBurner
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/core/AppBurner.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

This contract is used to burn the balance of the App contract


## State Variables
### ONE

```solidity
uint256 private immutable ONE = 1e18
```


### appOracle

```solidity
IAppOracle public appOracle
```


### app

```solidity
IApp public app
```


## Functions
### initialize

Initializes the AppBurner contract

This function is only callable once


```solidity
function initialize(address _appOracle, address _rzr, address _authority) external reinitializer(2);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_appOracle`|`address`|The address of the appOracle contract|
|`_rzr`|`address`|The address of the rzr contract|
|`_authority`|`address`|The address of the authority contract|


### burn

Burns the balance of the App contract

This function is only callable by the executor


```solidity
function burn() external onlyExecutor;
```

### calculateFloorUpdate

Calculates the new floor price based on the amount to burn and the total supply


```solidity
function calculateFloorUpdate(uint256 amountToBurn, uint256 totalSupply, uint256 floorPrice)
    public
    pure
    returns (uint256 newFloorPrice);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amountToBurn`|`uint256`|The amount of tokens to burn|
|`totalSupply`|`uint256`|The total supply of the App contract|
|`floorPrice`|`uint256`|The current floor price|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`newFloorPrice`|`uint256`|The new floor price|


### recoverERC20

Recovers ERC20 tokens from the contract

This function is only callable by the governor


```solidity
function recoverERC20(address token, uint256 amount) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The address of the token to recover|
|`amount`|`uint256`|The amount of tokens to recover|


### execute

Executes a function on the contract

This function is only callable by the governor


```solidity
function execute(address _to, uint256 _value, bytes calldata _data) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_to`|`address`|The address of the contract to execute the function on|
|`_value`|`uint256`|The value to send to the contract|
|`_data`|`bytes`|The data to send to the contract|


## Events
### Burned

```solidity
event Burned(uint256 amount, uint256 newFloorPrice);
```

