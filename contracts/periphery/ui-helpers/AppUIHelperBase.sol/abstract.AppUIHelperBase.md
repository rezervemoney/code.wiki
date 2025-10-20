# AppUIHelperBase
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/periphery/ui-helpers/AppUIHelperBase.sol)

**Author:**
RZR Protocol


## State Variables
### odos

```solidity
address public odos
```


### appOracle

```solidity
IAppOracle public appOracle
```


### staking

```solidity
IAppStaking public staking
```


### treasury

```solidity
IAppTreasury public treasury
```


### rzr

```solidity
IERC20 public rzr
```


### usdr

```solidity
IERC20 public usdr
```


### stakingToken

```solidity
IERC20 public stakingToken
```


### spotOracle

```solidity
IOracleV2 public spotOracle
```


### ethOracle

```solidity
IOracleV2 public ethOracle
```


### rebaseController

```solidity
IRebaseController public rebaseController
```


### staking4626

```solidity
IStaking4626 public staking4626
```


### referrals

```solidity
IAppReferrals public referrals
```


### totalReservesOracle

```solidity
ITotalReservesOracle public totalReservesOracle
```


### convertibles

```solidity
IAppConvertibles public convertibles
```


### usdtreasury

```solidity
IUSDTreasury public usdtreasury
```


## Functions
### constructor


```solidity
constructor(InitParams memory params) ;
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
    bool inCooldown; // whether the position is in cooldown
    bool inWithdrawCooldown; // whether the position is in withdraw cooldown
    bool isFrom4626; // whether the position is from the 4626 staking contract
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
    uint256 capacity; // capacity remaining in quote tokens
    IERC20 quoteToken; // token to accept as payment
    uint256 totalDebt; // total debt from bond
    uint256 maxPayout; // max tokens in/out
    uint256 sold; // RZR tokens out
    uint256 purchased; // quote tokens in
    uint256 startTime; // when the bond starts
    uint256 endTime; // when the bond ends
    uint256 initialPrice; // starting price in quote token
    uint256 finalPrice; // ending price in quote token
    uint256 currentPrice; // current price in quote token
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

