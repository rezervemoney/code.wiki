# AccessControlledMock
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/mocks/AccessControlledMock.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## State Variables
### governorOnlyTest

```solidity
bool public governorOnlyTest
```


### guardianOnlyTest

```solidity
bool public guardianOnlyTest
```


### policyOnlyTest

```solidity
bool public policyOnlyTest
```


### vaultOnlyTest

```solidity
bool public vaultOnlyTest
```


## Functions
### constructor


```solidity
constructor(address _auth) ;
```

### governorTest


```solidity
function governorTest() external onlyGovernor returns (bool);
```

### guardianTest


```solidity
function guardianTest() external onlyGuardian returns (bool);
```

### policyTest


```solidity
function policyTest() external onlyPolicy returns (bool);
```

