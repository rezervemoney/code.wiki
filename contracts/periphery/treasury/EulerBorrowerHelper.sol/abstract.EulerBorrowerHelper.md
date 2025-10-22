# EulerBorrowerHelper
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/periphery/treasury/EulerBorrowerHelper.sol)

**Inherits:**
[BaseTreasuryHelper](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/treasury/BaseTreasuryHelper.sol/abstract.BaseTreasuryHelper.md)


## State Variables
### evc

```solidity
IEVC public immutable evc
```


### borrowVault

```solidity
IEVault public immutable borrowVault
```


### collateralVault

```solidity
IEVault public immutable collateralVault
```


## Functions
### constructor


```solidity
constructor(address _evc, address _borrowVault, address _collateralVault) ;
```

### _collateral


```solidity
function _collateral() internal view returns (IERC20);
```

### _debt


```solidity
function _debt() internal view returns (IERC20);
```

### _repayAndReoveCollateral

Repay debt and remove collateral from Euler


```solidity
function _repayAndReoveCollateral(uint256 repayAmountOrShares, uint256 removeCollateralAmount, bool useShares)
    internal
    whenNotKilled;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`repayAmountOrShares`|`uint256`|The amount of debt to repay or the amount of shares to use to repay the debt|
|`removeCollateralAmount`|`uint256`|The amount of collateral to remove|
|`useShares`|`bool`|Whether to use shares to repay the debt|


### _addCollateralAndBorrow

Add collateral and borrow from Euler


```solidity
function _addCollateralAndBorrow(uint256 addCollateralAmount, uint256 borrowAmount, address receiver)
    internal
    whenNotKilled;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`addCollateralAmount`|`uint256`|The amount of collateral to add|
|`borrowAmount`|`uint256`|The amount of debt to borrow|
|`receiver`|`address`|The address to receive the borrowed tokens|


### _borrow

Borrow from Euler


```solidity
function _borrow(uint256 amount, address receiver)
    internal
    view
    whenNotKilled
    returns (IEVC.BatchItem memory item);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of debt to borrow|
|`receiver`|`address`|The address to receive the borrowed tokens|


### _repay

Repay debt


```solidity
function _repay(uint256 sharesOrAmount, bool useShares)
    internal
    view
    whenNotKilled
    returns (IEVC.BatchItem memory item);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`sharesOrAmount`|`uint256`|The amount of debt to repay or the amount of shares to use to repay the debt|
|`useShares`|`bool`|Whether to use shares to repay the debt|


### _addCollateral

Add collateral


```solidity
function _addCollateral(uint256 amount) internal view whenNotKilled returns (IEVC.BatchItem memory item);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of collateral to add|


### _removeCollateral

Remove collateral


```solidity
function _removeCollateral(uint256 amount) internal view whenNotKilled returns (IEVC.BatchItem memory item);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of collateral to remove|


