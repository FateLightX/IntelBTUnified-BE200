# Changelog

## 1.3.1-be200.2 - 2026-12-17

### Added

- Merged upstream IntelBTUnified v1.3.1 commit `0cb14b1`: opt-in `-btlfxa2dpcheck` Fast-Connect A2DP gate for Apple W1/H1/H2 headphones that connect but play no sound.

### Fixed

- Merged upstream IntelBTUnified v1.3.1 commit `84bc2aa`: preserved the original call target when patching the `-btlfxallowanyaddr` check.

### Preserved

- Kept the BE200 null-callback and interrupt-completion hardening from v1.3.1-be200.1 (`3f60de3`).
- BE200-only builds continue to embed only `ibt-0291-0291.sfi` and `ibt-0291-0291.ddc`; firmware is unchanged from upstream v1.3.0/v1.3.1.

## 1.3.1 - 2026-12-11

### Fixed

- Made interrupt-pipe timeout cleanup synchronous so the stack completion context cannot outlive `interruptPipeRead()`.
- Wait for pending interrupt completions before freeing the controller lock and pipe.
- Guarded the routed `IOUSBHostDevice::deviceRequest` path against an unavailable original function pointer or null self.

### Changed

- Added a Chinese BE200 build and installation guide.
- Documented the observed early-boot `RIP=0` panic, the unsafe completion lifetime, and the remaining hardware test boundary.
- Bumped the bundle version from 1.3.0 to 1.3.1.
