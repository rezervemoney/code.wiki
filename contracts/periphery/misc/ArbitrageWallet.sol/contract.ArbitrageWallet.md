# ArbitrageWallet
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/9c52d39d3cd7c994c18a6a66fc2dc228775612c0/contracts/periphery/misc/ArbitrageWallet.sol)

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

