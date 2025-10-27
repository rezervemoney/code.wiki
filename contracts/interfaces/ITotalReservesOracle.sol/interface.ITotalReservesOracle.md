# ITotalReservesOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/interfaces/ITotalReservesOracle.sol)


## Functions
### initialize

Initialize the total reserves oracle


```solidity
function initialize(address _authority, address _offchainUpdater) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_offchainUpdater`|`address`|The address of the offchain updater|


### getOnchainReserves

Get the onchain total reserves


```solidity
function getOnchainReserves() external view returns (uint256 _rzrReserves, uint256 _usdReserves);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_rzrReserves`|`uint256`|The total RZR reserves across all chains|
|`_usdReserves`|`uint256`|The total USD reserves across all chains|


### getOffchainReserves

Get the offchain total reserves


```solidity
function getOffchainReserves() external view returns (uint256 _rzrReserves, uint256 _usdReserves);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_rzrReserves`|`uint256`|The offchain RZR reserves|
|`_usdReserves`|`uint256`|The offchain USD reserves|


### getTotalReserves

Get the total reserves


```solidity
function getTotalReserves() external view returns (uint256 _rzrReserves, uint256 _usdReserves);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_rzrReserves`|`uint256`|The total RZR reserves|
|`_usdReserves`|`uint256`|The total USD reserves|


### updateReservesOffchain

Update the offchain reserves


```solidity
function updateReservesOffchain(uint256 _rzrReserves, uint256 _usdReserves) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rzrReserves`|`uint256`|The offchain RZR reserves|
|`_usdReserves`|`uint256`|The offchain USD reserves|


### setOffchainUpdater

Set the offchain updater


```solidity
function setOffchainUpdater(address _offchainUpdater) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_offchainUpdater`|`address`|The address of the offchain updater|


### overwriteCrosschainReserves

Overwrite the crosschain reserves for a specific chain


```solidity
function overwriteCrosschainReserves(uint256 eid, uint256 _rzrReserves, uint256 _usdReserves) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|
|`_rzrReserves`|`uint256`|The RZR reserves for the chain|
|`_usdReserves`|`uint256`|The USD reserves for the chain|


### setCrosschainReserves

Set the crosschain reserves for a specific chain (bridge permission)


```solidity
function setCrosschainReserves(uint256 eid, uint256 _rzrReserves, uint256 _usdReserves) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|
|`_rzrReserves`|`uint256`|The RZR reserves for the chain|
|`_usdReserves`|`uint256`|The USD reserves for the chain|


### getCrosschainReserves

Get the crosschain reserves for a specific chain


```solidity
function getCrosschainReserves(uint256 eid) external view returns (uint256 _rzrReserves, uint256 _usdReserves);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_rzrReserves`|`uint256`|The RZR reserves for the chain|
|`_usdReserves`|`uint256`|The USD reserves for the chain|


### setReservesCreditUsd

Set the reserves credit for USD


```solidity
function setReservesCreditUsd(uint256 _reservesCreditUsd) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_reservesCreditUsd`|`uint256`|The reserves credit for USD|


### setReservesCreditRzr

Set the reserves credit for RZR


```solidity
function setReservesCreditRzr(uint256 _reservesCreditRzr) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_reservesCreditRzr`|`uint256`|The reserves credit for RZR|


## Events
### ReservesOffchainUpdated
Emitted when the offchain reserves are updated


```solidity
event ReservesOffchainUpdated(
    uint256 indexed rzrReserves, uint256 indexed usdReserves, uint256 indexed lastUpdatedAt
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`rzrReserves`|`uint256`|The RZR reserves|
|`usdReserves`|`uint256`|The USD reserves|
|`lastUpdatedAt`|`uint256`|The last time the offchain reserves were updated|

### OffchainUpdaterUpdated
Emitted when the offchain updater is updated


```solidity
event OffchainUpdaterUpdated(address indexed offchainUpdater);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offchainUpdater`|`address`|The address of the offchain updater|

### CrosschainReservesUpdated
Emitted when the crosschain reserves are updated


```solidity
event CrosschainReservesUpdated(
    uint256 indexed eid, uint256 indexed rzrReserves, uint256 indexed usdReserves, uint256 lastUpdatedAt
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|
|`rzrReserves`|`uint256`|The RZR reserves for the chain|
|`usdReserves`|`uint256`|The USD reserves for the chain|
|`lastUpdatedAt`|`uint256`|The last time the crosschain reserves were updated|

### ReservesOnchainUpdated
Emitted when the onchain reserves are updated


```solidity
event ReservesOnchainUpdated(uint256 indexed rzrReserves, uint256 indexed usdReserves);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`rzrReserves`|`uint256`|The total RZR reserves across all chains|
|`usdReserves`|`uint256`|The total USD reserves across all chains|

### ReservesCreditUsdUpdated
Emitted when the reserves credit for USD is updated


```solidity
event ReservesCreditUsdUpdated(uint256 indexed reservesCreditUsd);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`reservesCreditUsd`|`uint256`|The reserves credit for USD|

### ReservesCreditRzrUpdated
Emitted when the reserves credit for RZR is updated


```solidity
event ReservesCreditRzrUpdated(uint256 indexed reservesCreditRzr);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`reservesCreditRzr`|`uint256`|The reserves credit for RZR|

