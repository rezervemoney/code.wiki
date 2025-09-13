# IBridgeL1
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/5331dd38f5b75feafed48e2010201cb8ba61cfef/contracts/interfaces/IBridgeL1.sol)


## Functions
### READ_CHANNEL

The read channel


```solidity
function READ_CHANNEL() external view returns (uint32);
```

### MAINNET_EID

The mainnet eid


```solidity
function MAINNET_EID() external view returns (uint32);
```

### bridgeL2Readers

The bridge L2 readers


```solidity
function bridgeL2Readers(uint32 eid) external view returns (address);
```

### totalReservesOracle

The total reserves oracle


```solidity
function totalReservesOracle() external view returns (ITotalReservesOracle);
```

### treasury

The treasury


```solidity
function treasury() external view returns (IAppTreasury);
```

### lstrzrOFT

The lstrzrOFT


```solidity
function lstrzrOFT() external view returns (address);
```

### lstRZR

The lstRZR


```solidity
function lstRZR() external view returns (IStaking4626);
```

### rzr

The rzr


```solidity
function rzr() external view returns (IERC20);
```

### flushRZR

Flush the rzr to the lstRZR oft adapter


```solidity
function flushRZR() external;
```

### registerBridges

Register a bridge on the target chain


```solidity
function registerBridges(uint32[] calldata _eids, address[] calldata _bridgeL2Readers) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eids`|`uint32[]`|The LayerZero endpoint IDs of the target chains|
|`_bridgeL2Readers`|`address[]`|The addresses of the bridges on the target chains|


### syncMainnetReserves

Sync the mainnet reserves to the total reserves oracle


```solidity
function syncMainnetReserves() external;
```

### syncL2Reserves

Read data from a single bridge on the target chain


```solidity
function syncL2Reserves(uint32 eid, bytes calldata _extraOptions) external payable returns (MessagingReceipt memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint32`|The LayerZero endpoint ID of the target chain|
|`_extraOptions`|`bytes`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`MessagingReceipt`|receipt LayerZero messaging receipt containing transaction details|


### quoteReadFee

Get estimated messaging fee for a cross-chain read operation


```solidity
function quoteReadFee(uint32 _eid, bytes calldata _extraOptions) external view returns (MessagingFee memory fee);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eid`|`uint32`|The LayerZero endpoint ID of the target chain|
|`_extraOptions`|`bytes`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`fee`|`MessagingFee`|Estimated LayerZero messaging fee structure|


## Events
### StateReceived
Emitted when cross-chain function data is successfully received


```solidity
event StateReceived(uint32 eid, uint256 rzrReserves, uint256 usdReserves);
```

### BridgeRegistered
Emitted when a bridge is registered


```solidity
event BridgeRegistered(uint32 eid, address bridgeL2Reader);
```

## Errors
### BridgeNotRegistered
Error thrown when a bridge is not registered


```solidity
error BridgeNotRegistered(uint32 eid);
```

