# IBridge
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4d4c0b2ef7baba2bd023a0b55e1e26aba311ac06/contracts/interfaces/IBridge.sol)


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

