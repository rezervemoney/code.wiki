# AccessControlledMock
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4d4c0b2ef7baba2bd023a0b55e1e26aba311ac06/contracts/mocks/AccessControlledMock.sol)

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

