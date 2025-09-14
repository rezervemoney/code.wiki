# OAppCoreProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/b28248cf9af31758f6a10424ecef636b2c70e851/contracts/periphery/oft/OAppCoreProxy.sol)

**Inherits:**
IOAppCore, OwnableUpgradeable

*Abstract contract implementing the IOAppCore interface with basic OApp configurations.*


## State Variables
### endpoint

```solidity
ILayerZeroEndpointV2 public endpoint;
```


### peers

```solidity
mapping(uint32 eid => bytes32 peer) public peers;
```


## Functions
### __OAppCoreProxy_init

*Constructor to initialize the OAppCore with the provided endpoint and delegate.*

*The delegate typically should be set as the owner of the contract.*


```solidity
function __OAppCoreProxy_init(address _endpoint, address _delegate) internal onlyInitializing;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_endpoint`|`address`|The address of the LOCAL Layer Zero endpoint.|
|`_delegate`|`address`|The delegate capable of making OApp configurations inside of the endpoint.|


### setPeer

Sets the peer address (OApp instance) for a corresponding endpoint.

*Only the owner/admin of the OApp can call this function.*

*Indicates that the peer is trusted to send LayerZero messages to this OApp.*

*Set this to bytes32(0) to remove the peer address.*

*Peer is a bytes32 to accommodate non-evm chains.*


```solidity
function setPeer(uint32 _eid, bytes32 _peer) public virtual onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eid`|`uint32`|The endpoint ID.|
|`_peer`|`bytes32`|The address of the peer to be associated with the corresponding endpoint.|


### _setPeer

Sets the peer address (OApp instance) for a corresponding endpoint.

*Indicates that the peer is trusted to send LayerZero messages to this OApp.*

*Set this to bytes32(0) to remove the peer address.*

*Peer is a bytes32 to accommodate non-evm chains.*


```solidity
function _setPeer(uint32 _eid, bytes32 _peer) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eid`|`uint32`|The endpoint ID.|
|`_peer`|`bytes32`|The address of the peer to be associated with the corresponding endpoint.|


### _getPeerOrRevert

Internal function to get the peer address associated with a specific endpoint; reverts if NOT set.
ie. the peer is set to bytes32(0).


```solidity
function _getPeerOrRevert(uint32 _eid) internal view virtual returns (bytes32);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_eid`|`uint32`|The endpoint ID.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes32`|peer The address of the peer associated with the specified endpoint.|


### setDelegate

Sets the delegate address for the OApp.

*Only the owner/admin of the OApp can call this function.*

*Provides the ability for a delegate to set configs, on behalf of the OApp, directly on the Endpoint contract.*


```solidity
function setDelegate(address _delegate) public onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_delegate`|`address`|The address of the delegate to be set.|


