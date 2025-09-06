# INoteKeeper
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/f534c112084c4ce1c39530148ab7177a3227a48e/contracts/interfaces/INoteKeeper.sol)


## Functions
### redeem


```solidity
function redeem(address _user, uint256[] memory _indexes) external returns (uint256);
```

### redeemAll


```solidity
function redeemAll(address _user) external returns (uint256);
```

### pushNote


```solidity
function pushNote(address to, uint256 index) external;
```

### pullNote


```solidity
function pullNote(address from, uint256 index) external returns (uint256 newIndex_);
```

### indexesFor


```solidity
function indexesFor(address _user) external view returns (uint256[] memory);
```

### pendingFor


```solidity
function pendingFor(address _user, uint256 _index) external view returns (uint256 payout_, bool matured_);
```

## Structs
### Note

```solidity
struct Note {
    uint256 payout;
    uint48 created;
    uint48 matured;
    uint48 redeemed;
    uint48 marketID;
}
```

