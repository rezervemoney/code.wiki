# RZR
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/72f8df83f3fc495a133929bb25d9fe6684725eba/contracts/core/RZR.sol)

**Inherits:**
OFT, ERC20Permit, [AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), [IApp](/contracts/interfaces/IApp.sol/interface.IApp.md)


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

