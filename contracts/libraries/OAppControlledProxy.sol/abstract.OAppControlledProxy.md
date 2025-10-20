# OAppControlledProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/libraries/OAppControlledProxy.sol)

**Inherits:**
[OAppProxy](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/oft/OAppProxy.sol/abstract.OAppProxy.md), [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


## Functions
### __OAppControlledProxy_init


```solidity
function __OAppControlledProxy_init(address _lzEndpoint, address _delegate, address _authority)
    internal
    onlyInitializing;
```

### _checkOwner


```solidity
function _checkOwner() internal view virtual override;
```

