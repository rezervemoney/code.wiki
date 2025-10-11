# CronWallet
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/9c52d39d3cd7c994c18a6a66fc2dc228775612c0/contracts/periphery/misc/CronWallet.sol)

**Inherits:**
Ownable


## State Variables
### bot

```solidity
address public bot;
```


### RZR

```solidity
IERC20 public immutable RZR;
```


### actions

```solidity
mapping(uint256 => Action) public actions;
```


### actionIdCounter

```solidity
uint256 public actionIdCounter;
```


### _actionIds

```solidity
EnumerableSet.UintSet private _actionIds;
```


## Functions
### constructor


```solidity
constructor(address _rzr) Ownable(msg.sender);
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

### addAction


```solidity
function addAction(string calldata _name, address _target, bytes calldata _data) external onlyOwner;
```

### updateAction


```solidity
function updateAction(uint256 _actionId, address _target, bytes calldata _data) external onlyOwner;
```

### removeAction


```solidity
function removeAction(uint256 _actionId) external onlyOwner;
```

### executeAllActions


```solidity
function executeAllActions() external onlyBot;
```

### recall


```solidity
function recall() external onlyOwner;
```

### _onlyBot


```solidity
function _onlyBot() internal view;
```

### _execute


```solidity
function _execute(uint256 _actionId) internal;
```

## Events
### ActionAdded

```solidity
event ActionAdded(uint256 actionId, address target, bytes data);
```

### ActionRemoved

```solidity
event ActionRemoved(uint256 actionId);
```

### ActionUpdated

```solidity
event ActionUpdated(uint256 actionId, address target, bytes data);
```

## Errors
### CronWalletNotBot

```solidity
error CronWalletNotBot(address caller);
```

### CronWalletExecuteFailed

```solidity
error CronWalletExecuteFailed(bytes data);
```

### CronWalletRecallFailed

```solidity
error CronWalletRecallFailed();
```

## Structs
### Action

```solidity
struct Action {
    string name;
    address target;
    bytes data;
}
```

