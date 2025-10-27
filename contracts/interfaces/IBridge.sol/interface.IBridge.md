# IBridge
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/interfaces/IBridge.sol)


## Functions
### getCurrentState

Get the current protocol state

This function is used to get the current protocol state


```solidity
function getCurrentState() external view returns (State memory);
```

## Structs
### State

```solidity
struct State {
    uint256 staking4626Rate;
    uint256 rzrSupply;
    uint256 lstRzrSupply;
    uint256 rzrReserves;
    uint256 usdReserves;
    uint256 updatedAt;
}
```

