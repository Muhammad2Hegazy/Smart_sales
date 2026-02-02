## 2025-05-14 - [Persistent Backdoors and Insecure Auth Features]
**Vulnerability:** Hardcoded MAC address backdoor and unauthenticated password reset.
**Learning:** Hardcoded backdoors (like 'E0:0A:F6:C3:BA:FF') can persist or re-appear in a codebase even after being marked as fixed. Insecure features like unauthenticated password resets and hidden registration buttons are often added for "developer convenience" but pose severe security risks.
**Prevention:** Strictly forbid hardcoded identifiers in authentication logic. Use automated scanning to detect known backdoor patterns. Ensure all sensitive operations (password reset, device registration) require proper authentication and authorization (e.g., admin-only).
