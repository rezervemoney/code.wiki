# RZR
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/core/RZR.sol)

**Inherits:**
OFT, ERC20Permit, [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), [IApp](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IApp.sol/interface.IApp.md)


## Functions
### constructor


```solidity
constructor(address _lzEndpoint, address _authority)
    OFT("Rezerve.money", "RZR", _lzEndpoint, msg.sender)
    ERC20Permit("Rezerve")
    Ownable(msg.sender);
```

### _checkOwner


```solidity
function _checkOwner() internal view virtual override;
```

### mint


```solidity
function mint(address account_, uint256 amount_) external override onlyPolicy whenNotPaused;
```

### burn


```solidity
function burn(uint256 amount) external override whenNotPaused;
```

