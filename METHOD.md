# Ledgerline review method

This page lists the tools we use in a review, what each one is good for, and where its limits are. It describes
the toolkit we actually run today. If a tool is not on this list, we do not use it.

## 1. Setup and recon

- We clone the repository at the commit you name and build it with your own compiler settings (Foundry or Hardhat).
  Every finding refers to that commit.
- We count the lines in scope (nSLOC) and map the inheritance tree.
- We build an attack-surface table with one row per external function: who can call it (anyone, a role, an
  initializer), what storage it writes, whether it moves tokens or ETH, and what it calls externally. Every row is
  ticked off during review.
- If something is already deployed, we read it with read-only RPC calls (`eth_getCode`, `eth_getStorageAt`,
  `eth_call`):
  - proxy type and implementation (EIP-1967, EIP-1822, beacon, minimal proxy, Safe);
  - owner and admin;
  - whether the deployed bytecode matches your source, with metadata and immutables masked.
- For re-reviews, we diff the code against the audited commit at function level: added, changed and removed
  functions, ignoring changes that only touch comments or formatting.

## 2. Code review

Every in-scope function is read in full. We check:
- access control;
- accounting: share and asset math, rounding direction, fee paths;
- external calls and reentrancy;
- token edge cases: fee-on-transfer, rebasing, missing return values, decimals;
- oracle and price inputs;
- signature handling: replay, malleability, domain separation;
- upgrade and initializer safety;
- what happens when an admin or integration address changes mid-flight.

The attack-surface table above is the checklist for this step.

## 3. Static analysis

- **Slither:** detectors run on the full build.
- **Semgrep:** the `p/smart-contracts` rule pack plus our own rules. Only security rules are kept; gas and style
  rules are filtered out.

The two tools' outputs are merged and de-duplicated, and lines flagged by both tools get extra weight. Every
remaining hit is traced in the code and either confirmed or dismissed with a written reason. A tool hit on its own
is never reported as a finding.

Aderyn is not part of the toolchain at the moment: its recent releases ship no Linux binary for our setup.

## 4. Fuzzing and invariant testing

- **Foundry** fuzz tests for single functions.
- **Foundry** invariant tests for whole systems: a handler drives random sequences of real actions (deposit,
  withdraw, claim, admin changes, time passing). Properties are checked after every step, for example "the
  contract's records match its token balances" or "nothing is released before the deadline".
- **Medusa** for longer coverage-guided campaigns when the Foundry runs are not enough.

You receive the invariants and handlers we wrote, so they can stay in your test suite.

## 5. Proofs of concept and fork tests

- Every finding rated Medium or higher comes with a Foundry test that reproduces it.
- When live state matters (deployed integrations, real token behaviour, oracle values), the test runs against a
  **local fork** of the chain at a fixed block.
- We never send transactions to a live network and never interact with other users' positions.
- Where we suggest a fix, we apply it to a local copy and run your existing tests plus the PoC against it before we
  send it.

## 6. Severity

- **High:** loss or lock of user or protocol funds, or loss of control, reachable without unusual preconditions.
- **Medium:** loss of funds or wrong amounts under specific but realistic preconditions, or a serious denial of
  service.
- **Low:** limited impact, or unlikely preconditions.
- **Informational:** no direct impact.

Each rating comes with its reasoning (impact x likelihood). We also say plainly what is at risk on-chain today, if
anything.

## Limits

- A time-boxed review lowers risk; it does not prove the absence of bugs.
- No formal verification is included.
- Off-chain components (front end, keepers, bots) are out of scope unless agreed in writing.
- Economic and governance attacks are covered only as far as they show up in the contract logic.
