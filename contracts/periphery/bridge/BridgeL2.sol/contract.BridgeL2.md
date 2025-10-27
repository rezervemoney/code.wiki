# BridgeL2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/periphery/bridge/BridgeL2.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), OAppRead, OAppOptionsType3, [IBridgeL2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IBridgeL2.sol/interface.IBridgeL2.md)


## State Variables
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


### LIQUID_STAKING_MAINNET
The liquid staking


```solidity
address public immutable LIQUID_STAKING_MAINNET = 0xB33f4B9C6f0624EdeAE8881c97381837760D52CB
```


### BOND_TOKEN_MAINNET

```solidity
address public immutable BOND_TOKEN_MAINNET = 0x3839A0DD920463eB5d8231eFe4d8c5edC44145eC
```


### BRIDGE_MAINNET

```solidity
address public immutable BRIDGE_MAINNET = 0x507427Db12766d70445C85e683eFD30143Bf99DF
```


### MAINNET_EID
The mainnet eid


```solidity
uint32 public immutable MAINNET_EID = 30101
```


### eid

```solidity
uint32 public immutable eid
```


### liquidStaking

```solidity
IStaking4626L2 public liquidStaking
```


### treasury

```solidity
IAppTreasury public treasury
```


### rzr

```solidity
IOFT public immutable rzr
```


### usdcOft
stargate usdc oft


```solidity
IOFT public immutable usdcOft
```


### usdc

```solidity
IERC20 public immutable usdc
```


## Functions
### constructor

Initialize the contract


```solidity
constructor(
    uint32 _eid,
    uint32 _readChannel,
    address _endpoint,
    address _authority,
    address _liquidStaking,
    address _treasury,
    address _rzr,
    address _usdc,
    address _usdcOft
) OAppRead(_endpoint, msg.sender) Ownable(msg.sender);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eid`|`uint32`|The EID of the L2 chain|
|`_readChannel`|`uint32`|The read channel to use|
|`_endpoint`|`address`|The endpoint to use|
|`_authority`|`address`|The address of the authority|
|`_liquidStaking`|`address`|The address of the liquid staking|
|`_treasury`|`address`|The address of the treasury|
|`_rzr`|`address`||
|`_usdc`|`address`||
|`_usdcOft`|`address`||


### receive


```solidity
receive() external payable;
```

### _checkOwner


```solidity
function _checkOwner() internal view virtual override;
```

### flushRzrToL1


```solidity
function flushRzrToL1() external payable onlyExecutor;
```

### flushUsdcToL1


```solidity
function flushUsdcToL1() external payable onlyExecutor;
```

### setReadChannel


```solidity
function setReadChannel(uint32 _channelId, bool _active) public virtual override onlyGovernor;
```

### syncRate

Sync the rate of the bridge


```solidity
function syncRate(bytes calldata _extraOptions) external payable onlyExecutor returns (MessagingReceipt memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_extraOptions`|`bytes`|Extra options for the read|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`MessagingReceipt`|receipt LayerZero messaging receipt containing transaction details|


### quoteReadFee

Quote the read fee


```solidity
function quoteReadFee(bytes calldata _extraOptions) external view returns (MessagingFee memory fee);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_extraOptions`|`bytes`|Extra options for the read|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`fee`|`MessagingFee`|The fee to pay for the read|


### _getCmd

Internal function to build the LayerZero read command for target function execution


```solidity
function _getCmd() internal view returns (bytes memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes`|cmd Encoded read command for LayerZero execution|


### _readData

Internal function to read data from a single bridge on the target chain


```solidity
function _readData(uint256 fee, bytes calldata _extraOptions) internal returns (MessagingReceipt memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`fee`|`uint256`|The fee to pay for the read|
|`_extraOptions`|`bytes`|Extra options for the read|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`MessagingReceipt`|receipt LayerZero messaging receipt containing transaction details|


### data

Get the state of the bridge

This function is used to get the state of the bridge


```solidity
function data() public view returns (uint32 _eid, uint256 _rzrReserves, uint256 _usdReserves);
```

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

