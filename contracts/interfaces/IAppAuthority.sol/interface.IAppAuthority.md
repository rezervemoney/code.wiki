# IAppAuthority
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/38634d2f39a38580fae65bce026f71bd29256509/contracts/interfaces/IAppAuthority.sol)

Interface for managing different roles and authorities in the application

*This interface defines the core access control functionality for the application, including role management,
treasury management, and candidate tracking for various roles in the system*


## Functions
### addGovernor

Adds a new governor to the system


```solidity
function addGovernor(address _newGovernor) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newGovernor`|`address`|The address of the new governor to add|


### addGuardian

Adds a new guardian to the system


```solidity
function addGuardian(address _newGuardian) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newGuardian`|`address`|The address of the new guardian to add|


### addPolicy

Adds a new policy to the system


```solidity
function addPolicy(address _newPolicy) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newPolicy`|`address`|The address of the new policy to add|


### addReserveManager

Adds a new reserve manager to the system


```solidity
function addReserveManager(address _newReserveManager) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newReserveManager`|`address`|The address of the new reserve manager to add|


### addExecutor

Adds a new executor to the system


```solidity
function addExecutor(address _newExecutor) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newExecutor`|`address`|The address of the new executor to add|


### addBondManager

Adds a new bond manager to the system


```solidity
function addBondManager(address _newBondManager) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newBondManager`|`address`|The address of the new bond manager to add|


### addReserveDepositor

Adds a new reserve depositor to the system


```solidity
function addReserveDepositor(address _newReserveDepositor) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newReserveDepositor`|`address`|The address of the new reserve depositor to add|


### removeGovernor

Removes an existing governor from the system


```solidity
function removeGovernor(address _oldGovernor) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldGovernor`|`address`|The address of the governor to remove|


### removeGuardian

Removes an existing guardian from the system


```solidity
function removeGuardian(address _oldGuardian) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldGuardian`|`address`|The address of the guardian to remove|


### removePolicy

Removes an existing policy from the system


```solidity
function removePolicy(address _oldPolicy) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldPolicy`|`address`|The address of the policy to remove|


### removeReserveManager

Removes an existing reserve manager from the system


```solidity
function removeReserveManager(address _oldReserveManager) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldReserveManager`|`address`|The address of the reserve manager to remove|


### removeExecutor

Removes an existing executor from the system


```solidity
function removeExecutor(address _oldExecutor) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldExecutor`|`address`|The address of the executor to remove|


### removeBondManager

Removes an existing bond manager from the system


```solidity
function removeBondManager(address _oldBondManager) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldBondManager`|`address`|The address of the bond manager to remove|


### setOperationsTreasury

Sets the operations treasury address


```solidity
function setOperationsTreasury(address _newOperationsTreasury) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newOperationsTreasury`|`address`|The address of the new operations treasury|


### setTreasury

Sets the treasury address


```solidity
function setTreasury(address _newTreasury) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newTreasury`|`address`|The address of the new treasury|


### setBridge

Sets the bridge address


```solidity
function setBridge(address _newBridge) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newBridge`|`address`|The address of the new bridge|


### removeReserveDepositor

Removes an existing reserve depositor from the system


```solidity
function removeReserveDepositor(address _oldReserveDepositor) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oldReserveDepositor`|`address`|The address of the reserve depositor to remove|


### isGovernor

Checks if an address is a governor


```solidity
function isGovernor(address account) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a governor, false otherwise|


### isBondManager

Checks if an address is a bond manager


```solidity
function isBondManager(address account) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a bond manager, false otherwise|


### isGuardian

Checks if an address is a guardian


```solidity
function isGuardian(address account) external view returns (bool);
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
function isPolicy(address account) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a policy, false otherwise|


### isExecutor

Checks if an address is an executor


```solidity
function isExecutor(address account) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is an executor, false otherwise|


### isTreasury

Checks if an address is the treasury


```solidity
function isTreasury(address account) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is the treasury, false otherwise|


### isReserveManager

Checks if an address is a reserve manager


```solidity
function isReserveManager(address account) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a reserve manager, false otherwise|


### isReserveDepositor

Checks if an address is a reserve depositor


```solidity
function isReserveDepositor(address account) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the address is a reserve depositor, false otherwise|


### operationsTreasury

Returns the address of the operations treasury


```solidity
function operationsTreasury() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|address The address of the operations treasury|


### treasury

Returns the treasury contract instance


```solidity
function treasury() external view returns (IAppTreasury);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IAppTreasury`|IAppTreasury The treasury contract instance|


### bridge

Returns the bridge address


```solidity
function bridge() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|address The address of the bridge|


### underEmergencyPause

Returns if the contract is under emergency pause


```solidity
function underEmergencyPause() external view returns (bool);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|bool True if the contract is under emergency pause, false otherwise|


### getAllCandidates

Returns an array of all candidates for a given role


```solidity
function getAllCandidates(bytes32 role) external view returns (address[] memory candidates);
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


### emergencyPause

Pauses the contract


```solidity
function emergencyPause() external;
```

### emergencyUnpause

Unpauses the contract


```solidity
function emergencyUnpause() external;
```

## Events
### TreasuryUpdated
Emitted when the treasury address is updated


```solidity
event TreasuryUpdated(address indexed newTreasury, address indexed oldTreasury);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`newTreasury`|`address`|The address of the new treasury|
|`oldTreasury`|`address`|The address of the old treasury|

### OperationsTreasuryUpdated
Emitted when the operations treasury address is updated


```solidity
event OperationsTreasuryUpdated(address indexed newOperationsTreasury, address indexed oldOperationsTreasury);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`newOperationsTreasury`|`address`|The address of the new operations treasury|
|`oldOperationsTreasury`|`address`|The address of the old operations treasury|

### BridgeUpdated
Emitted when the bridge address is updated


```solidity
event BridgeUpdated(address indexed newBridge, address indexed oldBridge);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`newBridge`|`address`|The address of the new bridge|
|`oldBridge`|`address`|The address of the old bridge|

