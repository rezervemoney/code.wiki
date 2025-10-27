# OAppProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/periphery/oft/OAppProxy.sol)

**Inherits:**
[OAppSenderProxy](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/oft/OAppSenderProxy.sol/abstract.OAppSenderProxy.md), [OAppReceiverProxy](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/oft/OAppReceiverProxy.sol/abstract.OAppReceiverProxy.md)

Abstract contract serving as the base for OApp implementation, combining OAppSender and OAppReceiver functionality.


## Functions
### __OAppProxy_init

Constructor to initialize the OApp with the provided endpoint and owner.


```solidity
function __OAppProxy_init(address _endpoint, address _delegate) internal onlyInitializing;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_endpoint`|`address`|The address of the LOCAL LayerZero endpoint.|
|`_delegate`|`address`|The delegate capable of making OApp configurations inside of the endpoint.|


### oAppVersion

Retrieves the OApp version information.


```solidity
function oAppVersion()
    public
    pure
    virtual
    override(OAppSenderProxy, OAppReceiverProxy)
    returns (uint64 senderVersion, uint64 receiverVersion);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`senderVersion`|`uint64`|The version of the OAppSender.sol implementation.|
|`receiverVersion`|`uint64`|The version of the OAppReceiver.sol implementation.|


