# IBridgeL2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/e603500aa052811a04852c617adf137d59e8676c/contracts/interfaces/IBridgeL2.sol)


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

### LIQUID_STAKING_MAINNET

The liquid staking


```solidity
function LIQUID_STAKING_MAINNET() external view returns (address);
```

### data

Get the state of the bridge

*This function is used to get the state of the bridge*


```solidity
function data() external view returns (uint32, uint256, uint256);
```

### syncRate

Sync the rate of the bridge


```solidity
function syncRate(bytes calldata _extraOptions) external payable returns (MessagingReceipt memory);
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


