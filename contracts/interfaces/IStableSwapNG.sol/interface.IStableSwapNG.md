# IStableSwapNG
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/interfaces/IStableSwapNG.sol)


## Functions
### A


```solidity
function A() external view returns (uint256);
```

### A_precise


```solidity
function A_precise() external view returns (uint256);
```

### DOMAIN_SEPARATOR


```solidity
function DOMAIN_SEPARATOR() external view returns (bytes32);
```

### D_ma_time


```solidity
function D_ma_time() external view returns (uint256);
```

### D_oracle


```solidity
function D_oracle() external view returns (uint256);
```

### N_COINS


```solidity
function N_COINS() external view returns (uint256);
```

### add_liquidity


```solidity
function add_liquidity(uint256[] memory _amounts, uint256 _min_mint_amount, address _receiver)
    external
    returns (uint256);
```

### admin_balances


```solidity
function admin_balances(uint256 arg0) external view returns (uint256);
```

### admin_fee


```solidity
function admin_fee() external view returns (uint256);
```

### allowance


```solidity
function allowance(address arg0, address arg1) external view returns (uint256);
```

### approve


```solidity
function approve(address _spender, uint256 _value) external returns (bool);
```

### balanceOf


```solidity
function balanceOf(address arg0) external view returns (uint256);
```

### balances


```solidity
function balances(uint256 i) external view returns (uint256);
```

### calc_token_amount


```solidity
function calc_token_amount(uint256[] memory _amounts, bool _is_deposit) external view returns (uint256);
```

### calc_withdraw_one_coin


```solidity
function calc_withdraw_one_coin(uint256 _burn_amount, int128 i) external view returns (uint256);
```

### coins


```solidity
function coins(uint256 arg0) external view returns (address);
```

### decimals


```solidity
function decimals() external view returns (uint8);
```

### dynamic_fee


```solidity
function dynamic_fee(int128 i, int128 j) external view returns (uint256);
```

### ema_price


```solidity
function ema_price(uint256 i) external view returns (uint256);
```

### exchange


```solidity
function exchange(int128 i, int128 j, uint256 _dx, uint256 _min_dy) external returns (uint256);
```

### exchange


```solidity
function exchange(int128 i, int128 j, uint256 _dx, uint256 _min_dy, address _receiver) external returns (uint256);
```

### exchange_received


```solidity
function exchange_received(int128 i, int128 j, uint256 _dx, uint256 _min_dy) external returns (uint256);
```

### exchange_received


```solidity
function exchange_received(int128 i, int128 j, uint256 _dx, uint256 _min_dy, address _receiver)
    external
    returns (uint256);
```

### fee


```solidity
function fee() external view returns (uint256);
```

### future_A


```solidity
function future_A() external view returns (uint256);
```

### future_A_time


```solidity
function future_A_time() external view returns (uint256);
```

### get_balances


```solidity
function get_balances() external view returns (uint256[] memory);
```

### get_dx


```solidity
function get_dx(int128 i, int128 j, uint256 dy) external view returns (uint256);
```

### get_dy


```solidity
function get_dy(int128 i, int128 j, uint256 dx) external view returns (uint256);
```

### get_p


```solidity
function get_p(uint256 i) external view returns (uint256);
```

### get_virtual_price


```solidity
function get_virtual_price() external view returns (uint256);
```

### initial_A


```solidity
function initial_A() external view returns (uint256);
```

### initial_A_time


```solidity
function initial_A_time() external view returns (uint256);
```

### last_price


```solidity
function last_price(uint256 i) external view returns (uint256);
```

### ma_exp_time


```solidity
function ma_exp_time() external view returns (uint256);
```

### ma_last_time


```solidity
function ma_last_time() external view returns (uint256);
```

### name


```solidity
function name() external view returns (string memory);
```

### nonces


```solidity
function nonces(address arg0) external view returns (uint256);
```

### offpeg_fee_multiplier


```solidity
function offpeg_fee_multiplier() external view returns (uint256);
```

### permit


```solidity
function permit(
    address _owner,
    address _spender,
    uint256 _value,
    uint256 _deadline,
    uint8 _v,
    bytes32 _r,
    bytes32 _s
) external returns (bool);
```

### price_oracle


```solidity
function price_oracle(uint256 i) external view returns (uint256);
```

### ramp_A


```solidity
function ramp_A(uint256 _future_A, uint256 _future_time) external;
```

### remove_liquidity


```solidity
function remove_liquidity(uint256 _burn_amount, uint256[] memory _min_amounts) external returns (uint256[] memory);
```

### remove_liquidity


```solidity
function remove_liquidity(uint256 _burn_amount, uint256[] memory _min_amounts, address _receiver)
    external
    returns (uint256[] memory);
```

### remove_liquidity


```solidity
function remove_liquidity(
    uint256 _burn_amount,
    uint256[] memory _min_amounts,
    address _receiver,
    bool _claim_admin_fees
) external returns (uint256[] memory);
```

### remove_liquidity_imbalance


```solidity
function remove_liquidity_imbalance(uint256[] memory _amounts, uint256 _max_burn_amount) external returns (uint256);
```

### remove_liquidity_imbalance


```solidity
function remove_liquidity_imbalance(uint256[] memory _amounts, uint256 _max_burn_amount, address _receiver)
    external
    returns (uint256);
```

### remove_liquidity_one_coin


```solidity
function remove_liquidity_one_coin(uint256 _burn_amount, int128 i, uint256 _min_received) external returns (uint256);
```

### remove_liquidity_one_coin


```solidity
function remove_liquidity_one_coin(uint256 _burn_amount, int128 i, uint256 _min_received, address _receiver)
    external
    returns (uint256);
```

### salt


```solidity
function salt() external view returns (bytes32);
```

### set_ma_exp_time


```solidity
function set_ma_exp_time(uint256 _ma_exp_time, uint256 _D_ma_time) external;
```

### set_new_fee


```solidity
function set_new_fee(uint256 _new_fee, uint256 _new_offpeg_fee_multiplier) external;
```

### stop_ramp_A


```solidity
function stop_ramp_A() external;
```

### stored_rates


```solidity
function stored_rates() external view returns (uint256[] memory);
```

### symbol


```solidity
function symbol() external view returns (string memory);
```

### totalSupply


```solidity
function totalSupply() external view returns (uint256);
```

### transfer


```solidity
function transfer(address _to, uint256 _value) external returns (bool);
```

### transferFrom


```solidity
function transferFrom(address _from, address _to, uint256 _value) external returns (bool);
```

### version


```solidity
function version() external view returns (string memory);
```

### withdraw_admin_fees


```solidity
function withdraw_admin_fees() external;
```

