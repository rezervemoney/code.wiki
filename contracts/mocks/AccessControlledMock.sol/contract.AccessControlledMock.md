# AccessControlledMock
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/74fcb7c1a91758c9904b48216e5d7163a5901d10/contracts/mocks/AccessControlledMock.sol)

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

