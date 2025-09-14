# ICurveNGPool
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/21156bae33272d906c1022af02add449c2b61d2b/contracts/interfaces/ICurveNGPool.sol)

**Inherits:**
IERC20Metadata

*Interface for Curve TwoCrypto-NG pool*


## Functions
### coins


```solidity
function coins(uint256 index) external view returns (address);
```

### balances


```solidity
function balances(uint256 index) external view returns (uint256);
```

### A


```solidity
function A() external view returns (uint256);
```

### gamma


```solidity
function gamma() external view returns (uint256);
```

### D


```solidity
function D() external view returns (uint256);
```

### token


```solidity
function token() external view returns (address);
```

### price_scale


```solidity
function price_scale() external view returns (uint256);
```

### price_oracle


```solidity
function price_oracle() external view returns (uint256);
```

### future_A_gamma_time


```solidity
function future_A_gamma_time() external view returns (uint256);
```

### future_A_gamma


```solidity
function future_A_gamma() external view returns (uint256);
```

### initial_A_gamma_time


```solidity
function initial_A_gamma_time() external view returns (uint256);
```

### initial_A_gamma


```solidity
function initial_A_gamma() external view returns (uint256);
```

### fee_gamma


```solidity
function fee_gamma() external view returns (uint256);
```

### mid_fee


```solidity
function mid_fee() external view returns (uint256);
```

### out_fee


```solidity
function out_fee() external view returns (uint256);
```

### allowed_extra_profit


```solidity
function allowed_extra_profit() external view returns (uint256);
```

### adjustment_step


```solidity
function adjustment_step() external view returns (uint256);
```

### admin_fee


```solidity
function admin_fee() external view returns (uint256);
```

### ma_time


```solidity
function ma_time() external view returns (uint256);
```

### get_virtual_price


```solidity
function get_virtual_price() external view returns (uint256);
```

### fee


```solidity
function fee() external view returns (uint256);
```

### get_dy


```solidity
function get_dy(uint256 i, uint256 j, uint256 dx) external view returns (uint256);
```

### get_dx


```solidity
function get_dx(uint256 i, uint256 j, uint256 dy) external view returns (uint256);
```

### last_prices


```solidity
function last_prices() external view returns (uint256);
```

### calc_token_amount


```solidity
function calc_token_amount(uint256[2] calldata amounts, bool deposit) external view returns (uint256);
```

### calc_withdraw_one_coin


```solidity
function calc_withdraw_one_coin(uint256 _token_amount, uint256 i) external view returns (uint256);
```

### exchange


```solidity
function exchange(uint256 i, uint256 j, uint256 dx, uint256 min_dy) external returns (uint256);
```

### exchange


```solidity
function exchange(uint256 i, uint256 j, uint256 dx, uint256 min_dy, address receiver) external returns (uint256);
```

### add_liquidity


```solidity
function add_liquidity(uint256[2] calldata amounts, uint256 min_mint_amount) external returns (uint256);
```

### add_liquidity


```solidity
function add_liquidity(uint256[2] calldata amounts, uint256 min_mint_amount, address receiver)
    external
    returns (uint256);
```

### remove_liquidity


```solidity
function remove_liquidity(uint256 amount, uint256[2] calldata min_amounts) external;
```

### remove_liquidity


```solidity
function remove_liquidity(uint256 amount, uint256[2] calldata min_amounts, address receiver) external;
```

### remove_liquidity_one_coin


```solidity
function remove_liquidity_one_coin(uint256 token_amount, uint256 i, uint256 min_amount) external;
```

### remove_liquidity_one_coin


```solidity
function remove_liquidity_one_coin(uint256 token_amount, uint256 i, uint256 min_amount, address receiver) external;
```

