# ITotalSupplyOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/b28248cf9af31758f6a10424ecef636b2c70e851/contracts/interfaces/ITotalSupplyOracle.sol)


## Functions
### initialize

Initialize the total supply oracle


```solidity
function initialize(address _authority, address _offchainUpdater, address _rzr) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_offchainUpdater`|`address`|The address of the offchain updater|
|`_rzr`|`address`|The address of the RZR token|


### getEnabledEids

Get the enabled eids


```solidity
function getEnabledEids() external view returns (uint256[] memory _enabledEids);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_enabledEids`|`uint256[]`|The enabled eids|


### isEidEnabled

Check if an eid is enabled


```solidity
function isEidEnabled(uint256 eid) external view returns (bool _enabled);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_enabled`|`bool`|The enabled status|


### getOnchainTotalSupply

Get the onchain total supply


```solidity
function getOnchainTotalSupply() external view returns (uint256 _onchainTotalSupply);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_onchainTotalSupply`|`uint256`|The onchain total supply|


### getOffchainTotalSupply

Get the offchain total supply


```solidity
function getOffchainTotalSupply() external view returns (uint256 _offchainTotalSupply);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_offchainTotalSupply`|`uint256`|The offchain total supply|


### getTotalSupply

Get the total supply


```solidity
function getTotalSupply() external view returns (uint256 _totalSupply);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_totalSupply`|`uint256`|The total supply|


### totalSupplyUnbacked

Get the total supply unbacked


```solidity
function totalSupplyUnbacked() external view returns (uint256 _totalSupplyUnbacked);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_totalSupplyUnbacked`|`uint256`|The total supply unbacked|


### toggleEid

Toggle the enabled status for a chain


```solidity
function toggleEid(uint256 eid) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|


### updateTotalSupplyOffchain

Update the offchain total supply


```solidity
function updateTotalSupplyOffchain(uint256 _offchainTotalSupply) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_offchainTotalSupply`|`uint256`|The offchain total supply|


### setOffchainUpdater

Set the offchain updater


```solidity
function setOffchainUpdater(address _offchainUpdater) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_offchainUpdater`|`address`|The address of the offchain updater|


### overwriteCrosschainTotalSupply

Overwrite the crosschain total supply


```solidity
function overwriteCrosschainTotalSupply(uint256 eid, uint256 _crosschainTotalSupply) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|
|`_crosschainTotalSupply`|`uint256`|The crosschain total supply|


### setCrosschainTotalSupply

Set the crosschain total supply


```solidity
function setCrosschainTotalSupply(uint256 eid, uint256 _crosschainTotalSupply) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|
|`_crosschainTotalSupply`|`uint256`|The crosschain total supply|


### setTotalSupplyCredit

Set the total supply credit


```solidity
function setTotalSupplyCredit(uint256 _totalSupplyCredit) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_totalSupplyCredit`|`uint256`|The total supply credit|


### setTotalSupplyUnbacked

Set the total supply unbacked


```solidity
function setTotalSupplyUnbacked(uint256 _totalSupplyUnbacked) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_totalSupplyUnbacked`|`uint256`|The total supply unbacked|


### setMaxDeviation

Set the max deviation


```solidity
function setMaxDeviation(uint256 _maxDeviation) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_maxDeviation`|`uint256`|The max deviation|


## Events
### MaxDeviationUpdated
Emitted when the max deviation is updated


```solidity
event MaxDeviationUpdated(uint256 indexed maxDeviation);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`maxDeviation`|`uint256`|The max deviation|

### TotalSupplyOffchainUpdated
Emitted when the offchain total supply is updated


```solidity
event TotalSupplyOffchainUpdated(uint256 indexed offchainTotalSupply, uint256 indexed lastUpdatedOffchainAt);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offchainTotalSupply`|`uint256`|The offchain total supply|
|`lastUpdatedOffchainAt`|`uint256`|The last time the offchain total supply was updated|

### OffchainUpdaterUpdated
Emitted when the offchain updater is updated


```solidity
event OffchainUpdaterUpdated(address indexed offchainUpdater);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offchainUpdater`|`address`|The address of the offchain updater|

### CrosschainTotalSupplyUpdated
Emitted when the crosschain total supply is updated


```solidity
event CrosschainTotalSupplyUpdated(
    uint256 indexed eid, uint256 indexed crosschainTotalSupply, uint256 indexed lastUpdatedAt
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|
|`crosschainTotalSupply`|`uint256`|The crosschain total supply|
|`lastUpdatedAt`|`uint256`|The last time the crosschain total supply was updated|

### TotalSupplyCreditUpdated
Emitted when the total supply credit is updated


```solidity
event TotalSupplyCreditUpdated(uint256 indexed totalSupplyCredit);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`totalSupplyCredit`|`uint256`|The total supply credit|

### TotalSupplyUnbackedUpdated
Emitted when the total supply unbacked is updated


```solidity
event TotalSupplyUnbackedUpdated(uint256 indexed totalSupplyUnbacked);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`totalSupplyUnbacked`|`uint256`|The total supply unbacked|

### EidToggled
Emitted when the enabled status for a chain is toggled


```solidity
event EidToggled(uint256 indexed eid, bool indexed enabled);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|
|`enabled`|`bool`|The enabled status|

