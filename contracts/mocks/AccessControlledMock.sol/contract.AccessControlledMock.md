# AccessControlledMock
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/801c0081d61a80c14604e3bfa7d0ef4b2b9b272b/contracts/mocks/AccessControlledMock.sol)

**Inherits:**
[AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## State Variables
### governorOnlyTest

```solidity
bool public governorOnlyTest;
```


### guardianOnlyTest

```solidity
bool public guardianOnlyTest;
```


### policyOnlyTest

```solidity
bool public policyOnlyTest;
```


### vaultOnlyTest

```solidity
bool public vaultOnlyTest;
```


## Functions
### constructor


```solidity
constructor(address _auth);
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

