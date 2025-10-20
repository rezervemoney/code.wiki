# DiaAdapterOracleCapped
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/oracles/pricefeeds/v2/DiaAdapterOracleCapped.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md), [IAggregatorV3](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAggregatorV3.sol/interface.IAggregatorV3.md)


## State Variables
### DIAL_ORACLE

```solidity
IDiaOracle public immutable DIAL_ORACLE
```


### asset

```solidity
IERC20Metadata public immutable asset
```


### lowerBound

```solidity
uint128 public immutable lowerBound
```


### upperBound

```solidity
uint128 public immutable upperBound
```


### key

```solidity
string public key
```


## Functions
### constructor


```solidity
constructor(IDiaOracle _diaOracle, string memory _key, address _asset, uint128 _lowerBound, uint128 _upperBound) ;
```

### description


```solidity
function description() external pure returns (string memory);
```

### version


```solidity
function version() external pure returns (uint256);
```

### getPriceForAmount

Get the price of an asset for a given amount

If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP


```solidity
function getPriceForAmount(uint256)
    external
    view
    override
    returns (uint256 rzrAssets, uint256 usdAssets, uint256 lastUpdatedAt);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAssets`|`uint256`|The amount of RZR assets|
|`usdAssets`|`uint256`|The amount of USD assets|
|`lastUpdatedAt`|`uint256`|The timestamp of the last update|


### latestAnswer


```solidity
function latestAnswer() external view returns (int256);
```

### decimals


```solidity
function decimals() external pure returns (uint8);
```

### latestRoundData


```solidity
function latestRoundData()
    public
    view
    override
    returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound);
```

### getRoundData


```solidity
function getRoundData(uint80)
    external
    view
    override
    returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound);
```

### getPriceAfterBounds


```solidity
function getPriceAfterBounds() public view returns (uint128 value, uint128 timestamp);
```

