## 2025-05-22 - [Hardcoded Developer MAC Address Backdoor]
**Vulnerability:** A hardcoded MAC address ('E0:0A:F6:C3:BA:FF') was used as a backdoor to bypass device registration and authorization checks during sign-in.
**Learning:** Hardcoded bypasses for "developer convenience" often persist in production and create significant security holes. Even if marked as "fixed" in history, they can re-appear if not properly purged from all layers (Auth, Repository, BLoC, DB comments).
**Prevention:** Use formal registration flows for all devices, including developer machines. Never hardcode identifiers or secrets for bypass logic. Use automated scans to detect hardcoded secrets/identifiers.
