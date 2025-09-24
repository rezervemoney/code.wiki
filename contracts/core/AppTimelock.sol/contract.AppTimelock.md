# AppTimelock
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/131a0ff7370a5f6e635f4ba5f14406a25c5684d9/contracts/core/AppTimelock.sol)

**Inherits:**
AccessControlEnumerable, TimelockController


## Functions
### constructor


```solidity
constructor(uint256 minDelay, address admin, address[] memory proposers)
    TimelockController(minDelay, proposers, proposers, admin);
```

### _grantRole


```solidity
function _grantRole(bytes32 role, address account)
    internal
    virtual
    override(AccessControlEnumerable, AccessControl)
    returns (bool);
```

### _revokeRole


```solidity
function _revokeRole(bytes32 role, address account)
    internal
    override(AccessControlEnumerable, AccessControl)
    returns (bool);
```

### supportsInterface


```solidity
function supportsInterface(bytes4 interfaceId)
    public
    view
    override(AccessControlEnumerable, TimelockController)
    returns (bool);
```

### getAllCandidates


```solidity
function getAllCandidates(bytes32 role) public view returns (address[] memory candidates);
```

### getAllProposers


```solidity
function getAllProposers() public view returns (address[] memory proposers);
```

### getAllExecutors


```solidity
function getAllExecutors() public view returns (address[] memory executors);
```

### getAllAdmins


```solidity
function getAllAdmins() public view returns (address[] memory admins);
```

### getAllCancellers


```solidity
function getAllCancellers() public view returns (address[] memory cancelers);
```

