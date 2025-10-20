# BaseTreasuryHelper
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/periphery/treasury/BaseTreasuryHelper.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## State Variables
### killed

```solidity
bool public killed
```


## Functions
### whenNotKilled


```solidity
modifier whenNotKilled() ;
```

### __BaseTreasuryHelper_init

Initializes the contract


```solidity
function __BaseTreasuryHelper_init(address _authority) internal;
```

### _treasury

Returns the treasury

This will return the treasury


```solidity
function _treasury() internal view returns (IAppTreasury);
```

### _rzr

Returns the rzr app

This will return the rzr app


```solidity
function _rzr() internal view returns (IApp);
```

### _mint

Mints rzr

This will mint rzr


```solidity
function _mint(address to, uint256 amount) internal;
```

### _burn

Burns rzr

This will burn rzr


```solidity
function _burn(uint256 amount) internal;
```

### _burnPendingBalance

Burns the pending balance of rzr

This will burn the pending balance of rzr


```solidity
function _burnPendingBalance() internal;
```

### kill

Kills the contract

This will prevent the contract from being used


```solidity
function kill() public onlyGuardianOrGovernor;
```

### _whenNotKilled


```solidity
function _whenNotKilled() internal view;
```

