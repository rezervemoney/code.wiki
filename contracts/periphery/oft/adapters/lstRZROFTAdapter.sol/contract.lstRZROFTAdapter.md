# lstRZROFTAdapter
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/55ed7511931a16f591cb9fe32eeb45dd9335139c/contracts/periphery/oft/adapters/lstRZROFTAdapter.sol)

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

