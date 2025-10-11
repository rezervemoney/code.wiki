# TokenList
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/9c52d39d3cd7c994c18a6a66fc2dc228775612c0/contracts/periphery/misc/TokenList.sol)

**Inherits:**
Ownable

This contract is used to manage the list of tokens


## State Variables
### _tokens

```solidity
EnumerableSet.AddressSet private _tokens;
```


### _lpTokens

```solidity
EnumerableSet.AddressSet private _lpTokens;
```


## Functions
### constructor


```solidity
constructor(address _owner) Ownable(_owner);
```

### addToken


```solidity
function addToken(address _token) external onlyOwner;
```

### addLpToken


```solidity
function addLpToken(address _token) external onlyOwner;
```

### removeToken


```solidity
function removeToken(address _token) external onlyOwner;
```

### removeLpToken


```solidity
function removeLpToken(address _token) external onlyOwner;
```

### getTokens


```solidity
function getTokens() external view returns (address[] memory);
```

### getLpTokens


```solidity
function getLpTokens() external view returns (address[] memory);
```

