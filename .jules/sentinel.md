# Sentinel Journal 🛡️

## 2025-01-24 - [CRITICAL] Persistence of Hardcoded MAC Address Backdoor
**Vulnerability:** A hardcoded developer MAC address ('E0:0A:F6:C3:BA:FF') was used as a backdoor to bypass device registration checks and automatically register the device with 'DEV' privileges.
**Learning:** Even if a memory or documentation states that a vulnerability has been fixed, it may still persist in the codebase. Always verify the code directly.
**Prevention:** Strictly enforce device registration via a secure, administrative process. Avoid any hardcoded exceptions in authentication and authorization logic.
