# OAppControlledProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/libraries/OAppControlledProxy.sol)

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

