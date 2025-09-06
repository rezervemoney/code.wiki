# MockERC4626
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/7385cc5593f71816f413d7c3c153536ce8c8a383/contracts/mocks/MockERC4626.sol)

**Inherits:**
ERC20, IERC4626

A mock ERC4626 vault that simulates a lending token that appreciates over time


## State Variables
### _asset

```solidity
ERC20 private immutable _asset;
```


### totalAssets

```solidity
uint256 public totalAssets;
```


### exchangeRate

```solidity
uint256 public exchangeRate = 1e18;
```


### lastUpdateTime

```solidity
uint256 public lastUpdateTime;
```


### interestRatePerSecond

```solidity
uint256 public interestRatePerSecond = 1e15;
```


## Functions
### constructor


```solidity
constructor(string memory name, string memory symbol, ERC20 asset_) ERC20(name, symbol);
```

### updateExchangeRate

Update the exchange rate based on time passed and interest accrued


```solidity
function updateExchangeRate() public;
```

### setInterestRatePerSecond

Set the interest rate per second


```solidity
function setInterestRatePerSecond(uint256 _rate) external;
```

### deposit

Deposit assets and mint shares


```solidity
function deposit(uint256 assets, address receiver) public override returns (uint256 shares);
```

### mint

Mint shares for assets


```solidity
function mint(uint256 shares, address receiver) public override returns (uint256 assets);
```

### withdraw

Withdraw assets by burning shares


```solidity
function withdraw(uint256 assets, address receiver, address owner) public override returns (uint256 shares);
```

### redeem

Redeem shares for assets


```solidity
function redeem(uint256 shares, address receiver, address owner) public override returns (uint256 assets);
```

### previewDeposit

Preview deposit


```solidity
function previewDeposit(uint256 assets) public view override returns (uint256);
```

### previewMint

Preview mint


```solidity
function previewMint(uint256 shares) public view override returns (uint256);
```

### previewWithdraw

Preview withdraw


```solidity
function previewWithdraw(uint256 assets) public view override returns (uint256);
```

### previewRedeem

Preview redeem


```solidity
function previewRedeem(uint256 shares) public view override returns (uint256);
```

### convertToShares

Convert assets to shares


```solidity
function convertToShares(uint256 assets) public view override returns (uint256);
```

### convertToAssets

Convert shares to assets


```solidity
function convertToAssets(uint256 shares) public view override returns (uint256);
```

### maxDeposit

Maximum deposit


```solidity
function maxDeposit(address) public pure override returns (uint256);
```

### maxMint

Maximum mint


```solidity
function maxMint(address) public pure override returns (uint256);
```

### maxWithdraw

Maximum withdraw


```solidity
function maxWithdraw(address owner) public view override returns (uint256);
```

### maxRedeem

Maximum redeem


```solidity
function maxRedeem(address owner) public view override returns (uint256);
```

### asset

Get the underlying asset address


```solidity
function asset() external view override returns (address);
```

### decimals

Decimals of the vault


```solidity
function decimals() public view override(ERC20, IERC20Metadata) returns (uint8);
```

