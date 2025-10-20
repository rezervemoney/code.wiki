# AppProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/core/AppProxy.sol)

**Inherits:**
ERC1967Proxy


## State Variables
### _admin

```solidity
address private immutable _admin
```


## Functions
### constructor


```solidity
constructor(address logic_, address admin_, bytes memory data_) payable ERC1967Proxy(logic_, data_);
```

### proxyAdmin

Returns the admin of this proxy.


```solidity
function proxyAdmin() public view virtual returns (address);
```

### implementation

Returns the implementation address of the proxy.


```solidity
function implementation() public view virtual returns (address);
```

### _fallback

If caller is the admin process the call internally, otherwise transparently fallback to the proxy behavior.


```solidity
function _fallback() internal virtual override;
```

### _dispatchUpgradeToAndCall

Upgrade the implementation of the proxy. See [ERC1967Utils-upgradeToAndCall](//home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/node_modules/@openzeppelin/contracts/proxy/ERC1967/ERC1967Utils.sol/library.ERC1967Utils.md#upgradetoandcall).
Requirements:
- If `data` is empty, `msg.value` must be zero.


```solidity
function _dispatchUpgradeToAndCall() private;
```

## Errors
### ProxyDeniedAdminAccess
The proxy caller is the current admin, and can't fallback to the proxy target.


```solidity
error ProxyDeniedAdminAccess();
```

