# IFarmingPoolsUI
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/interfaces/IFarmingPoolsUI.sol)


## Functions
### getPoolData

Get data for a single pool - main entry point


```solidity
function getPoolData(address user, address pool) external view returns (PoolData memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|User address to get data for|
|`pool`|`address`|Pool address|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`PoolData`|PoolData struct with all relevant information|


### getAllPoolsData

Get data for multiple pools in a single call - most efficient


```solidity
function getAllPoolsData(address user, address[] calldata pools) external view returns (PoolData[] memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|User address to get data for|
|`pools`|`address[]`|Array of pool addresses|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`PoolData[]`|Array of PoolData structs|


### setRzrOracle

Only callable by admin role

Set RZR oracle address


```solidity
function setRzrOracle(address _rzrOracle) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rzrOracle`|`address`|RZR oracle address|


### setPoolConfig

Only callable by admin role

Set complete pool configuration in one call


```solidity
function setPoolConfig(PoolConfig calldata poolConfig) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`poolConfig`|`PoolConfig`|Pool configuration to set|


### batchSetPoolConfigs

Only callable by admin role

Batch set multiple pool configurations


```solidity
function batchSetPoolConfigs(PoolConfig[] calldata poolsConfigs) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`poolsConfigs`|`PoolConfig[]`|Array of pool configurations to set|


### getPoolConfig

Get pool configuration


```solidity
function getPoolConfig(address pool) external view returns (PoolConfig memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Pool address to get configuration for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`PoolConfig`|PoolConfig struct with pool configuration|


### isPoolConfigured

Check if pool is configured


```solidity
function isPoolConfigured(address pool) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Pool address to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if pool is configured, false otherwise|


### rzrOracle

Get the RZR oracle address


```solidity
function rzrOracle() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of the RZR oracle contract|


### poolConfigs

Get pool configuration by address


```solidity
function poolConfigs(address pool) external view returns (PoolConfig memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Pool address to get configuration for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`PoolConfig`|PoolConfig struct with pool configuration|


### length

Get the total number of configured pools


```solidity
function length() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The length of the markets array|


### getAllPoolsDataPaginated

Similar to getAllStakingPositions in AppUIHelperRead with pagination

Get paginated pool data for all configured pools for a specific user


```solidity
function getAllPoolsDataPaginated(address user, uint256 startingIndex, uint256 endingIndex)
    external
    view
    returns (PoolData[] memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|User address to get data for|
|`startingIndex`|`uint256`|Starting index|
|`endingIndex`|`uint256`|Ending index|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`PoolData[]`|Array of PoolData structs for the requested page|


## Events
### PoolConfigSet
Emitted when a pool configuration is set


```solidity
event PoolConfigSet(address indexed pool, PoolType poolType, address gauge, address oracle);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|The address of the pool|
|`poolType`|`PoolType`|The type of the pool|
|`gauge`|`address`|The gauge address|
|`oracle`|`address`|The oracle address|

### RzrOracleUpdated
Emitted when the RZR oracle is updated


```solidity
event RzrOracleUpdated(address indexed oldOracle, address indexed newOracle);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`oldOracle`|`address`|The previous oracle address|
|`newOracle`|`address`|The new oracle address|

## Errors
### ZeroAddress
Thrown when a zero address is provided where it's not allowed


```solidity
error ZeroAddress();
```

### InvalidPoolAddress
Thrown when an invalid pool address is provided


```solidity
error InvalidPoolAddress();
```

## Structs
### PoolData
Pool data structure containing all relevant information about a user's position in a pool


```solidity
struct PoolData {
    address poolAddress;
    PoolType poolType;
    uint256 lpBalance;
    uint256 stakedBalance;
    uint256 usdValue;
}
```

**Properties**

|Name|Type|Description|
|----|----|-----------|
|`poolAddress`|`address`|The address of the farming pool|
|`poolType`|`PoolType`|The type of pool (PENDLE, SPECTRA, BEETS, etc.)|
|`lpBalance`|`uint256`|The user's LP token balance in the pool|
|`stakedBalance`|`uint256`|The user's staked balance in the gauge (if applicable)|
|`usdValue`|`uint256`|The USD value of the user's position|

### PoolConfig
Pool configuration structure for setting up pool parameters


```solidity
struct PoolConfig {
    address poolAddress;
    PoolType poolType;
    address gauge;
    address oracle;
}
```

**Properties**

|Name|Type|Description|
|----|----|-----------|
|`poolAddress`|`address`|The address of the farming pool|
|`poolType`|`PoolType`|The type of pool (PENDLE, SPECTRA, BEETS, etc.)|
|`gauge`|`address`|The address of the gauge contract for staking (if applicable)|
|`oracle`|`address`|The address of the oracle contract for price feeds|

## Enums
### PoolType
Each pool type represents a different DeFi protocol or farming mechanism

Enumeration of supported farming pool types


```solidity
enum PoolType {
    PENDLE, // Pendle protocol pools
    SPECTRA, // Spectra protocol pools
    BEETS, // Beethoven X (Beets) pools
    SHADOW, // Shadow protocol pools
    EQUALIZER, // Equalizer protocol pools
    EULER, // Euler protocol pools
    REZERVE, // Rezerve protocol pools
    BALANCER, // Balancer protocol pools
    CURVE, // Curve protocol pools
    UNISWAP // Uniswap protocol pools
}
```

