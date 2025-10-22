# UnbackedAccounting
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/periphery/security/UnbackedAccounting.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

Contract that tracks RZR outflows and manages unbacked supply in the treasury

This contract monitors RZR token movements and updates the treasury's unbacked supply accordingly


## State Variables
### monitoredContracts
The monitored contracts


```solidity
MonitoredContract[] public monitoredContracts
```


### rzrToken
The RZR token contract


```solidity
IApp public immutable rzrToken
```


### treasury
The treasury contract


```solidity
IAppTreasury public immutable treasury
```


### totalOutflow
The total outflow of all monitored contracts


```solidity
uint256 public totalOutflow
```


### totalUnbackedSupply
The total unbacked supply of all monitored contracts


```solidity
uint256 public totalUnbackedSupply
```


## Functions
### constructor

Constructor for UnbackedAccounting


```solidity
constructor(address _rzrToken, address _treasury, address _authority) ;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rzrToken`|`address`|The address of the RZR token contract|
|`_treasury`|`address`|The address of the treasury contract|
|`_authority`|`address`|The address of the authority contract|


### addMonitoredContract

Add a contract to monitoring for RZR outflows


```solidity
function addMonitoredContract(address _contractAddress, uint256 _unbackedSupply) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_contractAddress`|`address`|The address of the contract to monitor|
|`_unbackedSupply`|`uint256`|The unbacked supply of the contract|


### removeMonitoredContract

Remove a contract from monitoring


```solidity
function removeMonitoredContract(address _contractAddress) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_contractAddress`|`address`|The address of the contract to remove|


### update

Update the unbacked supply

This function is called by the executor to update the unbacked supply


```solidity
function update() external onlyExecutor;
```

### getMonitoredContracts

Get the monitored contracts


```solidity
function getMonitoredContracts() external view returns (MonitoredContract[] memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`MonitoredContract[]`|monitoredContracts The monitored contracts|


### getNetUnbackedSupply

Get the net unbacked supply


```solidity
function getNetUnbackedSupply() external view returns (uint256 _netUnbackedSupply);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_netUnbackedSupply`|`uint256`|The net unbacked supply|


### calculateUnbackedSupply

Calculate the unbacked supply


```solidity
function calculateUnbackedSupply()
    external
    view
    returns (uint256 _totalOutflow, uint256 _totalUnbackedSupply, uint256 _netUnbackedSupply);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_totalOutflow`|`uint256`|The total outflow|
|`_totalUnbackedSupply`|`uint256`|The total unbacked supply|
|`_netUnbackedSupply`|`uint256`|The net unbacked supply|


### _update

Update the unbacked supply

This function is called by the executor to update the unbacked supply


```solidity
function _update() internal;
```

### _preview

Preview the unbacked supply

This function is used to preview the unbacked supply


```solidity
function _preview()
    internal
    view
    returns (uint256 _totalOutflow, uint256 _totalUnbackedSupply, uint256 _netUnbackedSupply);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_totalOutflow`|`uint256`|The total outflow|
|`_totalUnbackedSupply`|`uint256`|The total unbacked supply|
|`_netUnbackedSupply`|`uint256`|The net unbacked supply|


## Events
### MonitoredContractAdded

```solidity
event MonitoredContractAdded(address indexed contractAddress, uint256 unbackedSupply);
```

### MonitoredContractUpdated

```solidity
event MonitoredContractUpdated(address indexed contractAddress, uint256 unbackedSupply);
```

### MonitoredContractRemoved

```solidity
event MonitoredContractRemoved(address indexed contractAddress);
```

### UnbackedSupplyUpdated

```solidity
event UnbackedSupplyUpdated(uint256 totalUnbackedSupply, uint256 totalOutflow, uint256 netUnbackedSupply);
```

## Structs
### MonitoredContract
The monitored contract


```solidity
struct MonitoredContract {
    /// @notice The address of the contract
    address contractAddress;
    /// @notice The unbacked supply of the contract
    uint256 unbackedSupply;
    /// @notice The outflow of the contract
    uint256 outflow;
}
```

