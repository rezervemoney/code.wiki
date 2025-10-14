# IBridge
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/72f8df83f3fc495a133929bb25d9fe6684725eba/contracts/interfaces/IBridge.sol)


## Functions
### getCurrentState

Get the current protocol state

*This function is used to get the current protocol state*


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

