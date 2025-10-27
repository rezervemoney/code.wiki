# AccessControlledMock
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/mocks/AccessControlledMock.sol)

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

