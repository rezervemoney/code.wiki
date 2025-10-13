# AccessControlledMock
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/6dbdd50db25f66edb77a0d55dc14d1b5b4e01626/contracts/mocks/AccessControlledMock.sol)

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

