# IAppProxy
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/core/AppProxy.sol)

**Inherits:**
IERC1967

Interface for {AppProxy}. In order to implement transparency, {AppProxy}
does not implement this interface directly, and its upgradeability mechanism is implemented by an internal dispatch
mechanism. The compiler is unaware that these functions are implemented by {AppProxy} and will not
include them in the ABI so this interface must be used to interact with it.


## Functions
### upgradeToAndCall


```solidity
function upgradeToAndCall(address, bytes calldata) external payable;
```

