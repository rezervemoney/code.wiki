# IAggregatorV3
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/9a01f9c21cff01622f94bb3c292ee0f3cc42cc4c/contracts/interfaces/IAggregatorV3.sol)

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

