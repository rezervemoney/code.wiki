# AppAuthority
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/core/AppAuthority.sol)

**Inherits:**
[IAppAuthority](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAppAuthority.sol/interface.IAppAuthority.md), AccessControlEnumerable, Pausable


## State Variables
### GOVERNOR_ROLE

```solidity
bytes32 public constant GOVERNOR_ROLE = keccak256("GOVERNOR_ROLE")
```


### GUARDIAN_ROLE

```solidity
bytes32 public constant GUARDIAN_ROLE = keccak256("GUARDIAN_ROLE")
```


### POLICY_ROLE

```solidity
bytes32 public constant POLICY_ROLE = keccak256("POLICY_ROLE")
```


### RESERVE_MANAGER_ROLE

```solidity
bytes32 public constant RESERVE_MANAGER_ROLE = keccak256("RESERVE_MANAGER_ROLE")
```


### EXECUTOR_ROLE

```solidity
bytes32 public constant EXECUTOR_ROLE = keccak256("EXECUTOR_ROLE")
```


### RESERVE_DEPOSITOR_ROLE

```solidity
bytes32 public constant RESERVE_DEPOSITOR_ROLE = keccak256("RESERVE_DEPOSITOR_ROLE")
```


### BOND_MANAGER_ROLE

```solidity
bytes32 public constant BOND_MANAGER_ROLE = keccak256("BOND_MANAGER_ROLE")
```


### operationsTreasury
Returns the address of the operations treasury


```solidity
address public override operationsTreasury
```


### treasury
Returns the treasury contract instance


```solidity
IAppTreasury public override treasury
```


### burner

```solidity
address public burner
```


### bridge
Returns the bridge address


```solidity
address public bridge
```


## Functions
### constructor


```solidity
constructor() ;
```

### onlyGovernor


```solidity
modifier onlyGovernor() ;
```

### onlyGovernorOrGuardian


```solidity
modifier onlyGovernorOrGuardian() ;
```

### setOperationsTreasury

Sets the operations treasury address


```solidity
function setOperationsTreasury(address _newOperationsTreasury) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newOperationsTreasury`|`address`|The address of the new operations treasury|


### setTreasury

Sets the treasury address


```solidity
function setTreasury(address _newTreasury) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newTreasury`|`address`|The address of the new treasury|


### setBridge

Sets the bridge address


```solidity
function setBridge(address _newBridge) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newBridge`|`address`|The address of the new bridge|


### emergencyPause

Pauses the contract


```solidity
function emergencyPause() external onlyGovernorOrGuardian;
```

### emergencyUnpause

Unpauses the contract


```solidity
function emergencyUnpause() external onlyGovernor;
```

### underEmergencyPause

Returns if the contract is under emergency pause


```solidity
function underEmergencyPause() external view override returns (bool);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the contract is under emergency pause, false otherwise|


### addGovernor

Adds a new governor to the system


```solidity
function addGovernor(address _newGovernor) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newGovernor`|`address`|The address of the new governor to add|


### addGuardian

Adds a new guardian to the system


```solidity
function addGuardian(address _newGuardian) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newGuardian`|`address`|The address of the new guardian to add|


### addPolicy

Adds a new policy to the system


```solidity
function addPolicy(address _newPolicy) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newPolicy`|`address`|The address of the new policy to add|


### addReserveManager

Adds a new reserve manager to the system


```solidity
function addReserveManager(address _newReserveManager) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newReserveManager`|`address`|The address of the new reserve manager to add|


### addReserveDepositor

Adds a new reserve depositor to the system


```solidity
function addReserveDepositor(address _newReserveDepositor) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newReserveDepositor`|`address`|The address of the new reserve depositor to add|


### addBondManager

Adds a new bond manager to the system


```solidity
function addBondManager(address _newBondManager) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newBondManager`|`address`|The address of the new bond manager to add|


### addExecutor

Adds a new executor to the system


```solidity
function addExecutor(address _newExecutor) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newExecutor`|`address`|The address of the new executor to add|


### removeGovernor

Removes an existing governor from the system


```solidity
function removeGovernor(address _oldGovernor) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldGovernor`|`address`|The address of the governor to remove|


### removeGuardian

Removes an existing guardian from the system


```solidity
function removeGuardian(address _oldGuardian) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldGuardian`|`address`|The address of the guardian to remove|


### removePolicy

Removes an existing policy from the system


```solidity
function removePolicy(address _oldPolicy) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldPolicy`|`address`|The address of the policy to remove|


### removeReserveManager

Removes an existing reserve manager from the system


```solidity
function removeReserveManager(address _oldReserveManager) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldReserveManager`|`address`|The address of the reserve manager to remove|


### removeReserveDepositor

Removes an existing reserve depositor from the system


```solidity
function removeReserveDepositor(address _oldReserveDepositor) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldReserveDepositor`|`address`|The address of the reserve depositor to remove|


### removeExecutor

Removes an existing executor from the system


```solidity
function removeExecutor(address _oldExecutor) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldExecutor`|`address`|The address of the executor to remove|


### removeBondManager

Removes an existing bond manager from the system


```solidity
function removeBondManager(address _oldBondManager) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldBondManager`|`address`|The address of the bond manager to remove|


### isGovernor

Checks if an address is a governor


```solidity
function isGovernor(address account) external view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a governor, false otherwise|


### isReserveDepositor

Checks if an address is a reserve depositor


```solidity
function isReserveDepositor(address account) external view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a reserve depositor, false otherwise|


### isReserveManager

Checks if an address is a reserve manager


```solidity
function isReserveManager(address account) external view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a reserve manager, false otherwise|


### isGuardian

Checks if an address is a guardian


```solidity
function isGuardian(address account) external view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a guardian, false otherwise|


### isPolicy

Checks if an address is a policy


```solidity
function isPolicy(address account) external view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a policy, false otherwise|


### isTreasury

Checks if an address is the treasury


```solidity
function isTreasury(address account) external view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is the treasury, false otherwise|


### isExecutor

Checks if an address is an executor


```solidity
function isExecutor(address account) external view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is an executor, false otherwise|


### isBondManager

Checks if an address is a bond manager


```solidity
function isBondManager(address account) external view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a bond manager, false otherwise|


### getAllCandidates

Returns an array of all candidates for a given role


```solidity
function getAllCandidates(bytes32 role) public view returns (address[] memory candidates);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`role`|`bytes32`|The role to get candidates for (e.g., GOVERNOR_ROLE, GUARDIAN_ROLE, etc.)|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`candidates`|`address[]`|Array of addresses that are candidates for the given role|


### getAllReserveDepositorCandidates

Returns an array of all reserve depositor candidates


```solidity
function getAllReserveDepositorCandidates() external view returns (address[] memory candidates);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`candidates`|`address[]`|Array of addresses that are reserve depositor candidates|


### getAllExecutorCandidates

Returns an array of all executor candidates


```solidity
function getAllExecutorCandidates() external view returns (address[] memory candidates);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`candidates`|`address[]`|Array of addresses that are executor candidates|


### getAllPolicyCandidates

Returns an array of all policy candidates


```solidity
function getAllPolicyCandidates() external view returns (address[] memory candidates);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`candidates`|`address[]`|Array of addresses that are policy candidates|


### getAllReserveManagerCandidates

Returns an array of all reserve manager candidates


```solidity
function getAllReserveManagerCandidates() external view returns (address[] memory candidates);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`candidates`|`address[]`|Array of addresses that are reserve manager candidates|


### getAllGuardianCandidates

Returns an array of all guardian candidates


```solidity
function getAllGuardianCandidates() external view returns (address[] memory candidates);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`candidates`|`address[]`|Array of addresses that are guardian candidates|


### getAllGovernorCandidates

Returns an array of all governor candidates


```solidity
function getAllGovernorCandidates() external view returns (address[] memory candidates);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`candidates`|`address[]`|Array of addresses that are governor candidates|


### getAllBondManagerCandidates

Returns an array of all bond manager candidates


```solidity
function getAllBondManagerCandidates() external view returns (address[] memory candidates);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`candidates`|`address[]`|Array of addresses that are bond manager candidates|


### _onlyGovernorOrGuardian


```solidity
function _onlyGovernorOrGuardian() internal view;
```

### _onlyGovernor


```solidity
function _onlyGovernor() internal view;
```

