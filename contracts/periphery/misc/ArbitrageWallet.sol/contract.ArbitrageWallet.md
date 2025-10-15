# ArbitrageWallet
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/801c0081d61a80c14604e3bfa7d0ef4b2b9b272b/contracts/periphery/misc/ArbitrageWallet.sol)

**Inherits:**
Ownable


## State Variables
### bot

```solidity
address public bot;
```


### SWAPPER

```solidity
address public immutable SWAPPER;
```


### TOKEN0

```solidity
IERC20 public immutable TOKEN0;
```


### TOKEN1

```solidity
IERC20 public immutable TOKEN1;
```


## Functions
### constructor


```solidity
constructor(address _swapper, address _token0, address _token1) Ownable(msg.sender);
```

### receive


```solidity
receive() external payable;
```

### onlyBot


```solidity
modifier onlyBot();
```

### setBot


```solidity
function setBot(address _bot) external onlyOwner;
```

### execute


```solidity
function execute(uint256 _value, bytes calldata _data) external payable onlyBot;
```

### bridge


```solidity
function bridge(address _token, uint256 _amount) external onlyBot;
```

### _onlyBot


```solidity
function _onlyBot() internal view;
```

### recall


```solidity
function recall() external onlyOwner;
```

## Errors
### ArbitrageWalletNotBot

```solidity
error ArbitrageWalletNotBot(address caller);
```

### ArbitrageWalletExecuteFailed

```solidity
error ArbitrageWalletExecuteFailed(bytes data);
```

### ArbitrageWalletRecallFailed

```solidity
error ArbitrageWalletRecallFailed();
```

