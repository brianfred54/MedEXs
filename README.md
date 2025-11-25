## MedEX

MedEX is a Clarity smart contract project for tracking the lifecycle and certifications of medical devices on Stacks.

The project includes the main Clarity contract `contracts/MedEX.clar`, a `Clarinet.toml` manifest for running tests and simnet, and Vitest-based tests under `tests/` that run against the Clarinet simnet via the `@hirosystems/clarinet-sdk`.

## Contents

- `contracts/MedEX.clar` — main Clarity contract implementing device lifecycle and certification tracking.
- `Clarinet.toml` — clarinet manifest; lists contract path and clarinet options used by the test environment.
- `settings/Devnet.toml` — devnet accounts and configuration used by Clarinet/simnet.
- `tests/MedEX.test.ts` — Vitest test harness that runs against the Clarinet simnet.
- `package.json` — project scripts and dependencies (vitest, clarinet-sdk, etc).

## Contract summary

High-level goal: provide a transparent on-chain registry of medical devices and their certifications issued by approved regulatory bodies.

Key storage and data structures
- `contract-owner` (data-var principal) — the deployer / owner of the contract.
- `timestamp-counter` (data-var uint) — simple incrementing timestamp used by the contract.
- `device-details` (map {device-id: uint} -> { owner: principal, current-status: uint, history: (list 10 {status: uint, timestamp: uint}) }) — per-device metadata and status history.
- `device-certifications` (map {device-id: uint, cert-type: uint} -> { issuer: principal, timestamp: uint, valid: bool }) — certification records for devices.
- `regulatory-bodies` (map {authority: principal, cert-type: uint} -> {approved: bool}) — approved authorities for each certification type.

Constants (status and certification types)
- Device statuses: `DEVICE_STATUS_MANUFACTURED`, `DEVICE_STATUS_TESTING`, `DEVICE_STATUS_DEPLOYED`, `DEVICE_STATUS_MAINTAINED`.
- Certification types: `CERT_TYPE_FDA`, `CERT_TYPE_CE`, `CERT_TYPE_ISO`, `CERT_TYPE_SAFETY`.

Error constants are defined as `ERR_*` values (e.g. `ERR_UNAUTHORIZED`, `ERR_INVALID_DEVICE`, etc.) which the contract returns via `asserts!` on invalid operations.

Public functions (high level)
- `register-device (device-id uint) (initial-status uint)` — register and create a device record. Requires valid device id and status; only contract owner or a caller marking the initial status as MANUFACTURED is allowed.
- `update-device-status (device-id uint) (new-status uint)` — update device current status and append to history (history capped at 10 entries). Only contract owner or device owner can update.
- `add-regulatory-body (authority principal) (cert-type uint)` — owner-only call to approve an authority for a cert type.
- `add-certification (device-id uint) (cert-type uint)` — called by an approved regulatory body to add a certification record for a device.
- `verify-certification (device-id uint) (cert-type uint)` — read-only call that returns whether a certification is valid for a device.

There are a few useful private/read-only helpers: `is-contract-owner`, `get-current-timestamp`, `is-valid-status`, `is-valid-certification-type`, `is-regulatory-body`, etc.

Notable commented functionality
- The contract contains commented-out helpers for revoking certifications, fetching device history, and retrieving current status — these show design intent and could be re-enabled after careful review.

## Developer setup

Prerequisites
- Node.js (14+ recommended; use an LTS version) and npm.
- Clarinet (installed globally) if you want to run clarinet locally. The repository already contains `Clarinet.toml` and `settings/Devnet.toml`.

Install dependencies

```bash
npm install
```

Run tests

This project uses Vitest and the `vitest-environment-clarinet` environment from the Clarinet SDK. Tests are defined in the `tests` folder and interact with the simnet provided by the Clarinet SDK.

Run the test suite:

```bash
npm test
```

There are also convenience scripts:
- `npm run test:report` — run tests and produce coverage/cost reports.
- `npm run test:watch` — watch tests and contracts for changes (requires chokidar-cli).

Run clarification/contract checks

Use Clarinet's `check` command to run contract static checks defined in `Clarinet.toml`. If you have Clarinet installed:

```bash
clarinet check
```

## Examples (using the Clarinet SDK in tests)

The test harness exposes a `simnet` global (see `vitest.config.js` which configures the Clarinet SDK setup). Here are minimal examples you can adapt in `tests/*.ts`.

Read-only example — verify certification:

```ts
// inside a vitest test
const accounts = simnet.getAccounts();
const addr = accounts.get("wallet_1")!;
const { result } = simnet.callReadOnlyFn("MedEX", "verify-certification", ["(tuple (device-id u1) (cert-type u1))"], addr);
// use Clarinet matchers to assert results: expect(result).toBeBool(true) or expect(result).toBeUint
```

Invoking public functions

Public functions (txs) are typically invoked from tests using the Clarinet SDK helpers (the exact helper depends on the SDK version). A pattern used in many projects is:

1. Create and sign a transaction calling the public function.
2. Submit it to the simnet and mine a block.

Check the Clarinet SDK docs for the concrete helper names and examples: https://docs.hiro.so/stacks/clarinet-js-sdk

## Configuration notes

- `Clarinet.toml` contains the contract path and `repl.analysis` options used by the test environment.
- `settings/Devnet.toml` contains seeded accounts (wallet_1..wallet_8, faucet, deployer) — these are useful for local testing and simnet runs.
