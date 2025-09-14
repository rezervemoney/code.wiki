# AppProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/8c4351adf5679577daf2434e9968b1907495c791/contracts/core/AppProxy.sol)

**Inherits:**
ERC1967Proxy


## State Variables
### _admin

```solidity
address private immutable _admin;
```


## Functions
### constructor


```solidity
constructor(address logic_, address admin_, bytes memory data_) payable ERC1967Proxy(logic_, data_);
```

### proxyAdmin

*Returns the admin of this proxy.*


```solidity
function proxyAdmin() public view virtual returns (address);
```

### implementation

*Returns the implementation address of the proxy.*


```solidity
function implementation() public view virtual returns (address);
```

### _fallback

*If caller is the admin process the call internally, otherwise transparently fallback to the proxy behavior.*


```solidity
function _fallback() internal virtual override;
```

### _dispatchUpgradeToAndCall

*Upgrade the implementation of the proxy. See [ERC1967Utils-upgradeToAndCall](/lib/euler-vault-kit/lib/permit2/lib/openzeppelin-contracts/contracts/mocks/UUPS/UUPSLegacy.sol/contract.UUPSUpgradeableLegacyMock.md#upgradetoandcall).
Requirements:
- If `data` is empty, `msg.value` must be zero.*


```solidity
function _dispatchUpgradeToAndCall() private;
```

## Errors
### ProxyDeniedAdminAccess
*The proxy caller is the current admin, and can't fallback to the proxy target.*


```solidity
error ProxyDeniedAdminAccess();
```

