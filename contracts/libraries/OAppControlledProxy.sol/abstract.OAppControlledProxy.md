# OAppControlledProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/0a3e6b3e26e0b2393d6b5ddf77dd82f7f7d84758/contracts/libraries/OAppControlledProxy.sol)

**Inherits:**
[OAppProxy](/contracts/periphery/oft/OAppProxy.sol/abstract.OAppProxy.md), [AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)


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

