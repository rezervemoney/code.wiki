# TotalReservesOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/oracles/crosschain/TotalReservesOracle.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), [ITotalReservesOracle](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/ITotalReservesOracle.sol/interface.ITotalReservesOracle.md)

Oracle for the total RZR and USD reserves across multiple chains

The total reserves oracle tracks RZR and USD reserves across multiple chains.
It uses layerzero to get the reserves from other chains and uses a server-side oracle to get
the reserves off-chain. The main reason for having two sources is to avoid the need for a
single point of failure.


## State Variables
### maxDeviation
The maximum deviation from the onchain reserves (1% = 0.01e18)


```solidity
uint256 public maxDeviation
```


### staleness
The staleness of the offchain reserves


```solidity
uint256 public staleness
```


### offchainRzrReserves
The offchain RZR reserves


```solidity
uint256 public offchainRzrReserves
```


### offchainUsdReserves
The offchain USD reserves


```solidity
uint256 public offchainUsdReserves
```


### lastUpdatedOffchainAt
The last time the offchain reserves were updated


```solidity
uint256 public lastUpdatedOffchainAt
```


### offchainUpdater
The address of the offchain updater


```solidity
address public offchainUpdater
```


### reservesCreditUsd
The reserves credit for the current epoch


```solidity
uint256 public reservesCreditUsd
```


### reservesCreditRzr
The reserves credit for the current epoch


```solidity
uint256 public reservesCreditRzr
```


### crosschainReserves
The crosschain reserves for each chain

Mapping from chain eid to a struct containing RZR and USD reserves


```solidity
mapping(uint256 eid => ChainReserves) public crosschainReserves
```


### _eids
The eids of the chains that are supported


```solidity
EnumerableSet.UintSet internal _eids
```


## Functions
### initialize

Initialize the total reserves oracle


```solidity
function initialize(address _authority, address _offchainUpdater) external reinitializer(4);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_authority`|`address`|The authority address|
|`_offchainUpdater`|`address`|The address of the offchain updater|


### getOnchainReserves

Get the onchain total reserves


```solidity
function getOnchainReserves() public view returns (uint256 _rzrReserves, uint256 _usdReserves);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`_rzrReserves`|`uint256`|The total RZR reserves across all chains|
|`_usdReserves`|`uint256`|The total USD reserves across all chains|


### getEids


```solidity
function getEids() external view returns (uint256[] memory);
```

### toggleEid


```solidity
function toggleEid(uint256 eid) external onlyGovernor;
```

### getOffchainReserves

Get the offchain total reserves


```solidity
function getOffchainReserves() public view returns (uint256 _rzrReserves, uint256 _usdReserves);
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
function setOffchainUpdater(address _offchainUpdater) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_offchainUpdater`|`address`|The address of the offchain updater|


### overwriteCrosschainReserves

Overwrite the crosschain reserves for a specific chain


```solidity
function overwriteCrosschainReserves(uint256 eid, uint256 _rzrReserves, uint256 _usdReserves)
    external
    onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint256`|The eid of the chain|
|`_rzrReserves`|`uint256`|The RZR reserves for the chain|
|`_usdReserves`|`uint256`|The USD reserves for the chain|


### setReservesCreditUsd

Set the reserves credit for USD


```solidity
function setReservesCreditUsd(uint256 _reservesCreditUsd) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_reservesCreditUsd`|`uint256`|The reserves credit for USD|


### setReservesCreditRzr

Set the reserves credit for RZR


```solidity
function setReservesCreditRzr(uint256 _reservesCreditRzr) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_reservesCreditRzr`|`uint256`|The reserves credit for RZR|


### setCrosschainReserves

Set the crosschain reserves for a specific chain (bridge permission)


```solidity
function setCrosschainReserves(uint256 eid, uint256 _rzrReserves, uint256 _usdReserves) external onlyBridge;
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


### setMaxDeviation

Set the maximum deviation allowed between onchain and offchain reserves


```solidity
function setMaxDeviation(uint256 _maxDeviation) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_maxDeviation`|`uint256`|The maximum deviation (in basis points, e.g., 0.01e18 = 1%)|


### setStaleness

Set the staleness period for offchain reserves


```solidity
function setStaleness(uint256 _staleness) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_staleness`|`uint256`|The staleness period in seconds|


## Structs
### ChainReserves
Struct to store reserves for a specific chain


```solidity
struct ChainReserves {
    uint256 rzrReserves;
    uint256 usdReserves;
    uint256 lastUpdatedAt;
}
```

