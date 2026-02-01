## 2025-05-15 - Hardcoded Backdoor Removal
**Vulnerability:** A hardcoded MAC address ('E0:0A:F6:C3:BA:FF') was used as a backdoor to bypass device registration and authentication checks in `AuthLocalDataSource`.
**Learning:** Hardcoded bypasses are often added during development for convenience but represent a critical security risk if left in production code. They can be discovered through simple string analysis of the binary or source code.
**Prevention:** Use a formal environment-based or configuration-based developer mode that is explicitly disabled in production builds. Never hardcode specific device identifiers or secrets in the codebase. Ensure all device registrations follow a unified, authenticated process.
