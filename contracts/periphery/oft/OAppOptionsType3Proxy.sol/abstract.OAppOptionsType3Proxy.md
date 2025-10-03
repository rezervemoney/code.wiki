# OAppOptionsType3Proxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/9a01f9c21cff01622f94bb3c292ee0f3cc42cc4c/contracts/periphery/oft/OAppOptionsType3Proxy.sol)

**Inherits:**
IOAppOptionsType3, OwnableUpgradeable

*Abstract contract implementing the IOAppOptionsType3 interface with type 3 options.*


## State Variables
### OPTION_TYPE_3

```solidity
uint16 internal constant OPTION_TYPE_3 = 3;
```


### enforcedOptions

```solidity
mapping(uint32 eid => mapping(uint16 msgType => bytes enforcedOption)) public enforcedOptions;
```


## Functions
### setEnforcedOptions

*Sets the enforced options for specific endpoint and message type combinations.*

*Only the owner/admin of the OApp can call this function.*

*Provides a way for the OApp to enforce things like paying for PreCrime, AND/OR minimum dst lzReceive gas amounts etc.*

*These enforced options can vary as the potential options/execution on the remote may differ as per the msgType.
eg. Amount of lzReceive() gas necessary to deliver a lzCompose() message adds overhead you dont want to pay
if you are only making a standard LayerZero message ie. lzReceive() WITHOUT sendCompose().*


```solidity
function setEnforcedOptions(EnforcedOptionParam[] calldata _enforcedOptions) public virtual onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_enforcedOptions`|`EnforcedOptionParam[]`|An array of EnforcedOptionParam structures specifying enforced options.|


### _setEnforcedOptions

*Sets the enforced options for specific endpoint and message type combinations.*

*Provides a way for the OApp to enforce things like paying for PreCrime, AND/OR minimum dst lzReceive gas amounts etc.*

*These enforced options can vary as the potential options/execution on the remote may differ as per the msgType.
eg. Amount of lzReceive() gas necessary to deliver a lzCompose() message adds overhead you dont want to pay
if you are only making a standard LayerZero message ie. lzReceive() WITHOUT sendCompose().*


```solidity
function _setEnforcedOptions(EnforcedOptionParam[] memory _enforcedOptions) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_enforcedOptions`|`EnforcedOptionParam[]`|An array of EnforcedOptionParam structures specifying enforced options.|


### combineOptions

Combines options for a given endpoint and message type.

*If there is an enforced lzReceive option:
- {gasLimit: 200k, msg.value: 1 ether} AND a caller supplies a lzReceive option: {gasLimit: 100k, msg.value: 0.5 ether}
- The resulting options will be {gasLimit: 300k, msg.value: 1.5 ether} when the message is executed on the remote lzReceive() function.*

*This presence of duplicated options is handled off-chain in the verifier/executor.*


```solidity
function combineOptions(uint32 _eid, uint16 _msgType, bytes calldata _extraOptions)
    public
    view
    virtual
    returns (bytes memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eid`|`uint32`|The endpoint ID.|
|`_msgType`|`uint16`|The OAPP message type.|
|`_extraOptions`|`bytes`|Additional options passed by the caller.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes`|options The combination of caller specified options AND enforced options.|


### _assertOptionsType3

*Internal function to assert that options are of type 3.*


```solidity
function _assertOptionsType3(bytes memory _options) internal pure virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_options`|`bytes`|The options to be checked.|


