# Assessment Finding HRDN-7230

- Finding source: Lynis system audit
- Condition: No malware scanner detected
- Classification: Valid finding
- Severity: Medium
- Risk: Malware could compromise the confidentiality, integrity, or availability of ePHI
- Treatment: Mitigate
- Remediation: Installed ClamAV, enabled signature updates, and scheduled daily scanning
- Validation: On-demand scan completed successfully with zero infected files
- Control mapping: NIST SP 800-53 SI-3 - Malicious Code Protection
- Reviewer: Kira Wootson
- Status: Closed
