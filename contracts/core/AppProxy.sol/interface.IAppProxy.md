# IAppProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/cdbb7f18fee48a117d03fc86c201100b056b7001/contracts/core/AppProxy.sol)

**Inherits:**
IERC1967

*Interface for {AppProxy}. In order to implement transparency, {AppProxy}
does not implement this interface directly, and its upgradeability mechanism is implemented by an internal dispatch
mechanism. The compiler is unaware that these functions are implemented by {AppProxy} and will not
include them in the ABI so this interface must be used to interact with it.*


## Functions
### upgradeToAndCall


```solidity
function upgradeToAndCall(address, bytes calldata) external payable;
```

