# IRebaseController
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/55ed7511931a16f591cb9fe32eeb45dd9335139c/contracts/interfaces/IRebaseController.sol)


## Functions
### app


```solidity
function app() external view returns (IApp);
```

### appOracle


```solidity
function appOracle() external view returns (IAppOracle);
```

### totalReservesOracle


```solidity
function totalReservesOracle() external view returns (ITotalReservesOracle);
```

### staking


```solidity
function staking() external view returns (IAppStaking);
```

### EPOCH


```solidity
function EPOCH() external view returns (uint256);
```

### lastEpochTime


```solidity
function lastEpochTime() external view returns (uint256);
```

### initialize

Initialize the rebase controller


```solidity
function initialize(
    address _rzr,
    address _appOracle,
    address _staking,
    address _authority,
    address _burner,
    address _totalReservesOracle
) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rzr`|`address`|The address of the RZR|
|`_appOracle`|`address`|The address of the app oracle contract|
|`_staking`|`address`|The address of the staking contract|
|`_authority`|`address`|The address of the authority contract|
|`_burner`|`address`|The address of the burner contract|
|`_totalReservesOracle`|`address`|The address of the total reserves oracle contract|


### setTargetPcts

Set the target percentages


```solidity
function setTargetPcts(uint256 _targetOpsPct, uint256 _minFloorPct, uint256 _maxFloorPct, uint256 _floorSlope)
    external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_targetOpsPct`|`uint256`|The target operations percentage|
|`_minFloorPct`|`uint256`|The minimum floor percentage|
|`_maxFloorPct`|`uint256`|The maximum floor percentage|
|`_floorSlope`|`uint256`|The floor slope|


### setAprVariables

Set the APR variables


```solidity
function setAprVariables(uint16 _floorApr, uint16 _ceilApr, uint16 _k1, uint16 _k2) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_floorApr`|`uint16`|The floor APR|
|`_ceilApr`|`uint16`|The ceiling APR|
|`_k1`|`uint16`|The k1 parameter|
|`_k2`|`uint16`|The k2 parameter|


### executeEpoch

Execute the epoch


```solidity
function executeEpoch() external;
```

### excessReserves

Get the excess reserves


```solidity
function excessReserves() external view returns (uint256 excessReserves);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`excessReserves`|`uint256`|The excess reserves|


### currentBackingRatio

Get the current backing ratio


```solidity
function currentBackingRatio() external view returns (uint256 backingRatio);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`backingRatio`|`uint256`|The current backing ratio|


### currentStakingRatio

Get the current staking ratio


```solidity
function currentStakingRatio() external view returns (uint256 stakingRatio);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`stakingRatio`|`uint256`|The current staking ratio|


### projectedEpochRate

Get the projected epoch rate


```solidity
function projectedEpochRate()
    external
    view
    returns (uint256 apr, uint256 epochRate, uint256 toStakers, uint256 toOps, uint256 toBurner);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`apr`|`uint256`|The APR|
|`epochRate`|`uint256`|The epoch rate|
|`toStakers`|`uint256`|The amount to mint to stakers|
|`toOps`|`uint256`|The amount to mint to operations|
|`toBurner`|`uint256`|The amount to mint to the burner|


### projectedEpochRateRaw

Get the projected epoch rate


```solidity
function projectedEpochRateRaw(uint256 pcv, uint256 totalSupply, uint256 rzrReserves, uint256 stakedSupply)
    external
    view
    returns (uint256 apr, uint256 epochRate, uint256 toStakers, uint256 toOps, uint256 toBurner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pcv`|`uint256`|The PCV|
|`totalSupply`|`uint256`|The total supply|
|`rzrReserves`|`uint256`|The RZR reserves in the treasury|
|`stakedSupply`|`uint256`|The staked supply|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`apr`|`uint256`|The APR|
|`epochRate`|`uint256`|The epoch rate|
|`toStakers`|`uint256`|The amount to mint to stakers|
|`toOps`|`uint256`|The amount to mint to operations|
|`toBurner`|`uint256`|The amount to mint to the burner|


## Events
### Rebased

```solidity
event Rebased(uint256 backingRatio, uint256 epochRate, uint256 tokensMinted, uint256 newFloorPrice);
```

### TargetPctsSet

```solidity
event TargetPctsSet(uint256 targetOpsPct, uint256 minFloorPct, uint256 maxFloorPct, uint256 floorSlope);
```

### AprVariablesSet

```solidity
event AprVariablesSet(uint16 floorApr, uint16 ceilApr, uint16 k1, uint16 k2);
```

