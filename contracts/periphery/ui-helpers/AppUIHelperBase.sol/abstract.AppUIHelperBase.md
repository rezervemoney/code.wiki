# AppUIHelperBase
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/684d533d5e2d9d7fd83925283648c8a02aa3225f/contracts/periphery/ui-helpers/AppUIHelperBase.sol)

**Author:**
RZR Protocol


## State Variables
### odos

```solidity
address public odos;
```


### appOracle

```solidity
IAppOracle public appOracle;
```


### staking

```solidity
IAppStaking public staking;
```


### treasury

```solidity
IAppTreasury public treasury;
```


### rzr

```solidity
IERC20 public rzr;
```


### usdr

```solidity
IERC20 public usdr;
```


### stakingToken

```solidity
IERC20 public stakingToken;
```


### spotOracle

```solidity
IOracleV2 public spotOracle;
```


### ethOracle

```solidity
IOracleV2 public ethOracle;
```


### rebaseController

```solidity
IRebaseController public rebaseController;
```


### staking4626

```solidity
IStaking4626 public staking4626;
```


### referrals

```solidity
IAppReferrals public referrals;
```


### totalReservesOracle

```solidity
ITotalReservesOracle public totalReservesOracle;
```


### convertibles

```solidity
IAppConvertibles public convertibles;
```


### loanToken

```solidity
IERC4626 public loanToken;
```


### loanTokenUnderlying

```solidity
IERC20 public loanTokenUnderlying;
```


### usdtreasury

```solidity
IUSDTreasury public usdtreasury;
```


## Functions
### constructor


```solidity
constructor(InitParams memory params);
```

## Events
### RewardsClaimed

```solidity
event RewardsClaimed(uint256 indexed positionId, uint256 amount);
```

## Structs
### ProtocolInfo

```solidity
struct ProtocolInfo {
    uint256 tvlRzr;
    uint256 tvlUsd;
    uint256 totalSupply;
    uint256 totalStaked;
    uint256 totalRewards;
    uint256 currentAPR;
    uint256 currentSpotPrice;
    uint256 currentEthPrice;
    uint256 unbackedSupply;
}
```

### ConvertibleProtocolInfo

```solidity
struct ConvertibleProtocolInfo {
    uint256 totalStaked;
    uint256 minConversionPremium;
    uint256 maxConversionPremium;
    uint256 minFixedInterestRate;
    uint256 maxFixedInterestRate;
    uint256 supplyCap;
    uint256 debtCap;
}
```

### TokenInfo

```solidity
struct TokenInfo {
    address token;
    string name;
    string symbol;
    uint256 balance;
    uint256 allowance;
    uint256 treasuryBalance;
    uint256 totalSupply;
    uint8 decimals;
    uint256 oraclePriceUsd;
}
```

### StakingPositionInfo

```solidity
struct StakingPositionInfo {
    address owner;
    uint256 id;
    uint256 amount;
    uint256 declaredValue;
    uint256 rewards;
    uint256 withdrawCooldownEnd;
    uint256 withdrawCooldownStart;
    bool isActive;
    bool inCooldown;
    bool inWithdrawCooldown;
    bool isFrom4626;
}
```

### ConvertiblePositionInfo

```solidity
struct ConvertiblePositionInfo {
    address owner;
    uint256 id;
    uint256 amountStaked;
    uint256 amountConvertible;
    uint256 fixedInterestRate;
    uint256 lockDuration;
    uint256 lockStartTime;
    uint256 priceConversion;
    uint256 priceEntry;
    uint256 interestClaimable;
    uint256 totalInterestClaimed;
    bool canConvert;
}
```

### BondVariables

```solidity
struct BondVariables {
    uint256 capacity;
    IERC20 quoteToken;
    uint256 totalDebt;
    uint256 maxPayout;
    uint256 sold;
    uint256 purchased;
    uint256 startTime;
    uint256 endTime;
    uint256 initialPrice;
    uint256 finalPrice;
    uint256 currentPrice;
}
```

### ProjectedEpochRate

```solidity
struct ProjectedEpochRate {
    uint256 apr;
    uint256 epochRate;
    uint256 toStakers;
    uint256 toOps;
    uint256 toBurner;
}
```

### InitParams

```solidity
struct InitParams {
    address staking;
    address convertibles;
    address treasury;
    address rzr;
    address usdr;
    address stakingToken;
    address rebaseController;
    address appOracle;
    address spotOracle;
    address ethOracle;
    address odos;
    address staking4626;
    address referrals;
    address totalReservesOracle;
    address usdtreasury;
}
```

