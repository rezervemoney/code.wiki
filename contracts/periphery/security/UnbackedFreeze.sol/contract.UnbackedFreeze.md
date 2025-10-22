# UnbackedFreeze
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/periphery/security/UnbackedFreeze.sol)

**Inherits:**
[AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

Contract that can be invoked by executors to evaluate the protocol's backing invariant and, if violated,
attempt to pause critical protocol contracts (Treasury, Staking and Bond Depository).
Bad debt is defined as:  actual RZR supply (including unbacked supply) minus total reserves (actual reserves + credit).
If the bad debt exceeds the configured `BAD_DEBT_THRESHOLD`, this contract will:
1. Pause the Treasury (must implement `pause()` & be guardian-gated).
2. Attempt to pause the Staking and Bond Depository contracts. These calls are executed using a low-level `call`
and are therefore tolerant to targets that do not expose a `pause()` selector – the failure is simply emitted.


