# lstRZROFTAdapter
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/46b3093b2ab410d83135d3d965c8ce464d21d98a/contracts/periphery/oft/adapters/lstRZROFTAdapter.sol)

**Inherits:**
OFTAdapter, [AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## Functions
### constructor


```solidity
constructor(address _oft, address _lzEndpoint, address _authority)
    OFTAdapter(_oft, _lzEndpoint, msg.sender)
    Ownable(msg.sender);
```

### _checkOwner


```solidity
function _checkOwner() internal view virtual override;
```

### recall


```solidity
function recall(address _token) external onlyGovernor;
```

### execute


```solidity
function execute(address _to, bytes calldata _data) external onlyGovernor;
```

