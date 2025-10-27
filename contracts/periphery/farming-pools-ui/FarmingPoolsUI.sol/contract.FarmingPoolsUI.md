# FarmingPoolsUI
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/periphery/farming-pools-ui/FarmingPoolsUI.sol)

**Inherits:**
AccessControl, [IFarmingPoolsUI](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IFarmingPoolsUI.sol/interface.IFarmingPoolsUI.md)

This contract provides both unified and individual pool data access methods

Unified contract to fetch user data from various farming pools with optimized structure


## State Variables
### _poolConfigs

```solidity
mapping(address => PoolConfig) private _poolConfigs
```


### markets

```solidity
address[] public markets
```


### rzrOracle

```solidity
address public rzrOracle
```


## Functions
### constructor


```solidity
constructor(address _rzrOracle) ;
```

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
function setRzrOracle(address _rzrOracle) external onlyRole(DEFAULT_ADMIN_ROLE);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rzrOracle`|`address`|RZR oracle address|


### setPoolConfig

Only callable by admin role

Set complete pool configuration in one call


```solidity
function setPoolConfig(PoolConfig calldata poolConfig) external onlyRole(DEFAULT_ADMIN_ROLE);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`poolConfig`|`PoolConfig`|Pool configuration to set|


### batchSetPoolConfigs

Only callable by admin role

Batch set multiple pool configurations


```solidity
function batchSetPoolConfigs(PoolConfig[] calldata poolsConfigs) external onlyRole(DEFAULT_ADMIN_ROLE);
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


### _getPoolData

Core function to get protocol data


```solidity
function _getPoolData(address user, address pool) internal view returns (PoolData memory poolData);
```

