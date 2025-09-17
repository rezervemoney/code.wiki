# IBridge
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/684d533d5e2d9d7fd83925283648c8a02aa3225f/contracts/interfaces/IBridge.sol)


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

