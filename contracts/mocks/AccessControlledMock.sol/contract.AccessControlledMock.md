# AccessControlledMock
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/6fdd612cd60f320cc4a715fe35b945ecf89f7578/contracts/mocks/AccessControlledMock.sol)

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

