# IL0EndpointV2
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/interfaces/IL0EndpointV2.sol)


## Functions
### delegates


```solidity
function delegates(address) external view returns (address);
```

### setConfig


```solidity
function setConfig(address, address, SetConfigParam[] calldata) external;
```

### getConfig


```solidity
function getConfig(address, address, uint32, uint32) external view returns (bytes memory);
```

### skip


```solidity
function skip(
    address _oapp, //the Oapp address
    uint32 _srcEid, //source chain endpoint id
    bytes32 _sender, //the byte32 format of sender address
    uint64 _nonce // the message nonce you wish to skip to
)
    external;
```

### setSendLibrary


```solidity
function setSendLibrary(address _oapp, uint32 _eid, address _newLib) external;
```

### getSendLibrary


```solidity
function getSendLibrary(address _sender, uint32 _eid) external view returns (address lib);
```

### isDefaultSendLibrary


```solidity
function isDefaultSendLibrary(address _sender, uint32 _eid) external view returns (bool);
```

### setReceiveLibrary


```solidity
function setReceiveLibrary(address _oapp, uint32 _eid, address _newLib, uint256 _gracePeriod) external;
```

### getReceiveLibrary


```solidity
function getReceiveLibrary(address _receiver, uint32 _eid) external view returns (address lib, bool isDefault);
```

### setReceiveLibraryTimeout


```solidity
function setReceiveLibraryTimeout(address _oapp, uint32 _eid, address _lib, uint256 _gracePeriod) external;
```

### receiveLibraryTimeout


```solidity
function receiveLibraryTimeout(address _receiver, uint32 _eid) external view returns (address lib, uint256 expiry);
```

