# Changelog

## 1.3.1 - 2026-12-11

### Fixed

- Made interrupt-pipe timeout cleanup synchronous so the stack completion context cannot outlive `interruptPipeRead()`.
- Wait for pending interrupt completions before freeing the controller lock and pipe.
- Guarded the routed `IOUSBHostDevice::deviceRequest` path against an unavailable original function pointer or null self.

### Changed

- Added a Chinese BE200 build and installation guide.
- Documented the observed early-boot `RIP=0` panic, the unsafe completion lifetime, and the remaining hardware test boundary.
- Bumped the bundle version from 1.3.0 to 1.3.1.
