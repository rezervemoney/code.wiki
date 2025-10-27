# OracleV2CL
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/oracles/pricefeeds/others/OracleV2CL.sol)

**Inherits:**
[IAggregatorV3](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAggregatorV3.sol/interface.IAggregatorV3.md)


## State Variables
### appOracle

```solidity
IAppOracle public appOracle
```


### rzrSpotOracle

```solidity
IOracleV2 public rzrSpotOracle
```


### asset

```solidity
address public asset
```


### amount

```solidity
uint256 public amount
```


## Functions
### constructor


```solidity
constructor(IAppOracle _appOracle, IOracleV2 _rzrSpotOracle, address _asset, uint256 _amount) ;
```

### getPrice


```solidity
function getPrice() public view returns (int256 usd);
```

### decimals

Returns the number of decimals used to get its user representation


```solidity
function decimals() external pure override returns (uint8);
```

### description

Returns the description of the oracle


```solidity
function description() external pure override returns (string memory);
```

### version

Returns the version of the oracle


```solidity
function version() external pure override returns (uint256);
```

### latestAnswer

Returns the latest answer (TWAP price)


```solidity
function latestAnswer() external view override returns (int256);
```

### latestRoundData

Returns the latest round data

Returns the TWAP as the answer with current timestamp


```solidity
function latestRoundData()
    public
    view
    override
    returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound);
```

### getRoundData

Returns round data for a specific round

For this implementation, returns the same as latestRoundData


```solidity
function getRoundData(uint80)
    external
    view
    override
    returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound);
```

