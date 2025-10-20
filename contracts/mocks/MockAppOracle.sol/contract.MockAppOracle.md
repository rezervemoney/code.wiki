# MockAppOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/mocks/MockAppOracle.sol)

**Inherits:**
[IAppOracle](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAppOracle.sol/interface.IAppOracle.md)


## State Variables
### rzrAmounts

```solidity
mapping(address => uint256) public rzrAmounts
```


### usdAmounts

```solidity
mapping(address => uint256) public usdAmounts
```


### tokenPrice

```solidity
uint256 public tokenPrice = 1e18
```


## Functions
### setPrice


```solidity
function setPrice(address asset, uint256 rzrAmount, uint256 usdAmount) external;
```

### getPriceForAmount


```solidity
function getPriceForAmount(address asset, uint256 amount)
    external
    view
    returns (uint256 rzrAmount, uint256 usdAmount, uint256 timestamp);
```

### initialize


```solidity
function initialize(address _authority, address _app) external override;
```

### updateOracle


```solidity
function updateOracle(address token, address oracle, uint256 maxStaleness) external override;
```

### getPrice


```solidity
function getPrice(address token)
    external
    view
    override
    returns (uint256 rzrAmount, uint256 usdAmount, uint256 lastUpdatedAt);
```

### getPriceForAmountInFloor


```solidity
function getPriceForAmountInFloor(address token, uint256 amount)
    external
    view
    override
    returns (uint256 rzrAmount, uint256 usdAmount, uint256 lastUpdatedAt);
```

### getTokenPrice


```solidity
function getTokenPrice() external view override returns (uint256);
```

### setTokenPrice


```solidity
function setTokenPrice(uint256 newFloorPrice) external override;
```

