# IAggregatorV3
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/38634d2f39a38580fae65bce026f71bd29256509/contracts/interfaces/IAggregatorV3.sol)

Copied directly from chainlink website as standard interface for oracles


## Functions
### decimals


```solidity
function decimals() external view returns (uint8);
```

### description


```solidity
function description() external view returns (string memory);
```

### version


```solidity
function version() external view returns (uint256);
```

### latestAnswer


```solidity
function latestAnswer() external view returns (int256);
```

### getRoundData


```solidity
function getRoundData(uint80 _roundId)
    external
    view
    returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound);
```

### latestRoundData


```solidity
function latestRoundData()
    external
    view
    returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound);
```

