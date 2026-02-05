## 2025-05-15 - Hardcoded MAC Address Backdoor Persistence
**Vulnerability:** A hardcoded developer MAC address ('E0:0A:F6:C3:BA:FF') was used as a bypass for device registration and authentication logic across multiple layers (Data Source, Repository, BLoC).
**Learning:** Even if memory or project history suggests a vulnerability has been fixed, it may still persist or have been re-introduced. Hardcoded bypasses often spread across architectural layers for "developer convenience".
**Prevention:** Always use physical search tools (grep) to verify the absence of known hardcoded secrets or backdoors. Implement automated checks to detect hardcoded identifiers in security-critical paths.
