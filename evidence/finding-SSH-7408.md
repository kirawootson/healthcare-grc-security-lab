# Assessment Finding SSH-7408

- Finding source: Lynis system audit
- Condition: Unnecessary SSH forwarding features were enabled
- Validation: Confirmed TCP, agent, and X11 forwarding were enabled
- Classification: Valid finding
- Severity: Medium
- Risk: A compromised SSH account could create tunnels or forward credentials
- Treatment: Mitigate
- Remediation: Disabled TCP, agent, and X11 forwarding; reduced session limits
- Validation result: Effective SSH configuration confirmed
- Control mapping: NIST SP 800-53 AC-17 - Remote Access
- Reviewer: Kira Wootson
- Status: Closed
