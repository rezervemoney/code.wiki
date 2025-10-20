# RebaseController
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/core/RebaseController.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), [IRebaseController](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IRebaseController.sol/interface.IRebaseController.md)

Minimal reference implementation of RZR's bonding-curve logic.
─ Calculates backing ratio β = PCV / supply
─ Determines epochic rebase rate r_t using piece-wise curve
─ Mints RZR supply for stakers each epoch once called by a keeper
─ Exposes view helpers for front-end gauges


## State Variables
### EPOCH

```solidity
uint256 public immutable EPOCH = 23 hours
```


### app

```solidity
IApp public app
```


### appOracle

```solidity
IAppOracle public appOracle
```


### totalReservesOracle

```solidity
ITotalReservesOracle public totalReservesOracle
```


### staking

```solidity
IAppStaking public staking
```


### burner

```solidity
address public burner
```


### lastEpochTime

```solidity
uint256 public lastEpochTime
```


### targetOpsPct

```solidity
uint256 public targetOpsPct
```


### minFloorPct

```solidity
uint256 public minFloorPct
```


### maxFloorPct

```solidity
uint256 public maxFloorPct
```


### floorSlope

```solidity
uint256 public floorSlope
```


### floorApr

```solidity
uint16 public floorApr
```


### ceilApr

```solidity
uint16 public ceilApr
```


### k1

```solidity
uint16 public k1
```


### k2

```solidity
uint16 public k2
```


## Functions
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
) public reinitializer(6);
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
    external
    onlyGovernor;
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
function setAprVariables(uint16 _floorApr, uint16 _ceilApr, uint16 _k1, uint16 _k2) external onlyGovernor;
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
function executeEpoch() external onlyExecutor;
```

### currentBackingRatio

Get the current backing ratio


```solidity
function currentBackingRatio() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|backingRatio The current backing ratio|


### currentStakingRatio

Get the current staking ratio


```solidity
function currentStakingRatio() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|stakingRatio The current staking ratio|


### excessReserves

Get the excess reserves


```solidity
function excessReserves() public view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|excessReserves The excess reserves|


### projectedEpochRate

Get the projected epoch rate


```solidity
function projectedEpochRate()
    public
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


```solidity
function projectedEpochRateRaw(uint256 pcv, uint256 totalSupply, uint256 rzrReserves, uint256 stakedSupply)
    public
    view
    returns (uint256 apr, uint256 epochMint, uint256 toStakers, uint256 toOps, uint256 toBurner);
```

