# BridgeL1
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/periphery/bridge/BridgeL1.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), OAppRead, OAppOptionsType3, [IBridgeL1](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IBridgeL1.sol/interface.IBridgeL1.md)


## State Variables
### MAINNET_EID

```solidity
uint32 public immutable MAINNET_EID = 30101
```


### READ_CHANNEL
The read channel


```solidity
uint32 public READ_CHANNEL
```


### READ_TYPE
Message type identifier for read operations


```solidity
uint16 public constant READ_TYPE = 1
```


### bridgeL2Readers
The bridge L2 readers


```solidity
mapping(uint32 eid => address bridgeL2Reader) public bridgeL2Readers
```


### totalReservesOracle
The total reserves oracle


```solidity
ITotalReservesOracle public totalReservesOracle
```


### treasury
The treasury


```solidity
IAppTreasury public treasury
```


### lstrzrOFT

```solidity
address public lstrzrOFT
```


### lstRZR

```solidity
IStaking4626 public lstRZR
```


### rzr

```solidity
IERC20 public rzr
```


## Functions
### constructor

Initialize the cross-chain read contract

Sets up LayerZero connectivity and establishes read channel peer relationship


```solidity
constructor(
    uint32 _readChannel,
    address _endpoint,
    address _authority,
    address _totalReservesOracle,
    address _treasury,
    address _lstrzrOFT,
    address _lstRZR,
    address _rzr
) OAppRead(_endpoint, msg.sender) Ownable(msg.sender);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_readChannel`|`uint32`|Read channel ID for this contract's operations|
|`_endpoint`|`address`|LayerZero endpoint address on the source chain|
|`_authority`|`address`||
|`_totalReservesOracle`|`address`||
|`_treasury`|`address`||
|`_lstrzrOFT`|`address`||
|`_lstRZR`|`address`||
|`_rzr`|`address`||


### _checkOwner


```solidity
function _checkOwner() internal view virtual override;
```

### registerBridges

Register a bridge on the target chain


```solidity
function registerBridges(uint32[] calldata _eids, address[] calldata _bridgeL2Readers) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eids`|`uint32[]`|The LayerZero endpoint IDs of the target chains|
|`_bridgeL2Readers`|`address[]`|The addresses of the bridges on the target chains|


### setReadChannel


```solidity
function setReadChannel(uint32 _channelId, bool _active) public virtual override onlyGovernor;
```

### syncMainnetReserves

Sync the mainnet reserves to the total reserves oracle


```solidity
function syncMainnetReserves() external onlyExecutor;
```

### syncL2Reserves

Read data from a single bridge on the target chain


```solidity
function syncL2Reserves(uint32 eid, bytes calldata _extraOptions)
    external
    payable
    onlyExecutor
    returns (MessagingReceipt memory);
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


### flushRZR

Flush the rzr to the lstRZR oft adapter


```solidity
function flushRZR() external onlyExecutor;
```

### _readData

Internal function to read data from a single bridge on the target chain


```solidity
function _readData(uint32 eid, uint256 fee, bytes calldata _extraOptions)
    internal
    returns (MessagingReceipt memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eid`|`uint32`|The LayerZero endpoint ID of the target chain|
|`fee`|`uint256`||
|`_extraOptions`|`bytes`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`MessagingReceipt`|receipt LayerZero messaging receipt containing transaction details|


### _getCmd

Internal function to build the LayerZero read command for target function execution


```solidity
function _getCmd(uint32 _eid, address _targetContractAddress) internal view returns (bytes memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eid`|`uint32`|The LayerZero endpoint ID of the target chain|
|`_targetContractAddress`|`address`|The address of the target contract|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes`|cmd Encoded read command for LayerZero execution|


### _lzReceive

Internal function to process the received data from the target chain


```solidity
function _lzReceive(
    Origin calldata,
    bytes32, /*_guid*/
    bytes calldata _message,
    address, /*_executor*/
    bytes calldata /*_extraData*/
)
    internal
    override;
```

