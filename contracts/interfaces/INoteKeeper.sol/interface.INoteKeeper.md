# INoteKeeper
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/interfaces/INoteKeeper.sol)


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
    uint256 payout; // gOHM remaining to be paid
    uint48 created; // time market was created
    uint48 matured; // timestamp when market is matured
    uint48 redeemed; // time market was redeemed
    uint48 marketID; // market ID of deposit. uint48 to avoid adding a slot.
}
```

