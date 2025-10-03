# UserRoleChecker
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/9a01f9c21cff01622f94bb3c292ee0f3cc42cc4c/contracts/periphery/ui-helpers/UserRoleChecker.sol)

A UI helper contract that provides read functions
to check various user roles and conditions with detailed metrics


## State Variables
### appOracle
The app oracle


```solidity
IAppOracle public immutable appOracle;
```


### spotOracle
The spot oracle


```solidity
IOracleV2 public immutable spotOracle;
```


## Functions
### constructor

Constructor


```solidity
constructor(address _appOracle, address _spotOracle);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_appOracle`|`address`|The address of the app oracle|
|`_spotOracle`|`address`|The address of the spot oracle|


### checkIfHolding

Check if a user is holding a specific set of tokens


```solidity
function checkIfHolding(address user, IERC20 token, IERC20[] memory forwarders)
    public
    view
    returns (bool isHolding, uint256 totalUsdValue, uint256 rzrValue);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user to check|
|`token`|`IERC20`|The token to check|
|`forwarders`|`IERC20[]`|The addresses of the forwarders to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`isHolding`|`bool`|Whether the user is holding the tokens|
|`totalUsdValue`|`uint256`|The total USD value of the tokens|
|`rzrValue`|`uint256`|The total RZR value of the tokens|


### checkIfHoldingMultiple

Check if a user is holding a specific set of tokens


```solidity
function checkIfHoldingMultiple(address user, IERC20[] memory tokens, IERC20[][] memory forwarders)
    public
    view
    returns (bool isHolding, uint256 totalUsdValue, uint256 rzrValue);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user to check|
|`tokens`|`IERC20[]`|The addresses of the tokens to check|
|`forwarders`|`IERC20[][]`|The addresses of the forwarders to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`isHolding`|`bool`|Whether the user is holding the tokens|
|`totalUsdValue`|`uint256`|The total USD value of the tokens|
|`rzrValue`|`uint256`|The total RZR value of the tokens|


### checkIfHoldingWithData

Check if a user is holding a specific set of tokens


```solidity
function checkIfHoldingWithData(address user, bytes memory data)
    public
    view
    returns (bool isHolding, uint256 totalUsdValue, uint256 rzrValue);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user to check|
|`data`|`bytes`|The data to decode|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`isHolding`|`bool`|Whether the user is holding the tokens|
|`totalUsdValue`|`uint256`|The total USD value of the tokens|
|`rzrValue`|`uint256`|The total RZR value of the tokens|


### getUsdValue

Get the USD value of a user's holdings


```solidity
function getUsdValue(address user, bytes memory data) public view returns (uint256 totalUsdValue);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user to check|
|`data`|`bytes`|The data to decode|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`totalUsdValue`|`uint256`|The total USD value of the user's holdings|


### getRzrValue

Get the RZR value of a user's holdings


```solidity
function getRzrValue(address user, bytes memory data) public view returns (uint256 totalRzrValue);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user to check|
|`data`|`bytes`|The data to decode|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`totalRzrValue`|`uint256`|The total RZR value of the user's holdings|


### spotPrice

Get the spot price


```solidity
function spotPrice() public view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|spotPrice The spot price|


## Structs
### CheckIfHoldingParams

```solidity
struct CheckIfHoldingParams {
    IERC20 token;
    IERC20[] forwarders;
}
```

### CheckIfHoldingMultipleParams

```solidity
struct CheckIfHoldingMultipleParams {
    CheckIfHoldingParams[] params;
}
```

