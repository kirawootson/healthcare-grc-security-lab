# Healthcare GRC Security Lab

## Project Overview
This project documents a security and compliance assessment of a simulated healthcare server that stores electronic protected health information (ePHI). The lab demonstrates evidence collection, control testing, risk assessment, remediation tracking, and executive reporting.

> This environment contains simulated records only. No real patient information or PHI is included.

## Business Scenario
The assessed Ubuntu server represents a clinical system used to store sensitive patient records. The objective was to evaluate whether administrative and technical safeguards adequately protect the confidentiality, integrity, and availability of ePHI.

## Assessment Highlights
- Assessed 8 security controls
- Collected and reviewed technical evidence
- Performed a 262-test Lynis security assessment
- Validated and closed one false-positive finding
- Remediated two valid medium-severity findings
- Created a risk register and control-assessment matrix
- Prepared an executive summary for leadership

## Controls Implemented and Tested
- Least-privilege access to simulated ePHI
- Host-based firewall protection
- SSH key authentication and remote-access hardening
- Audit logging for patient-record activity
- Automatic security updates
- AIDE file-integrity monitoring
- Fail2ban brute-force protection
- ClamAV malware protection

## Framework Alignment
- HIPAA Security Rule
- NIST SP 800-53
- CIS-aligned Linux hardening practices

## Repository Structure
- `evidence/` – Sanitized control-testing and validation evidence
- `reports/control-assessment-matrix.csv` – Control conclusions and mappings
- `reports/risk-register.csv` – Inherent and residual risk analysis
- `reports/risk-scoring-methodology.md` – Risk-rating methodology
- `reports/executive-summary.md` – Leadership-level assessment results

## Key Assessment Decisions
- PKGS-7388 was closed as a false positive after confirming active Ubuntu security repositories.
- SSH-7408 was validated and remediated by disabling unnecessary forwarding features.
- HRDN-7230 was mitigated through malware scanning and scheduled monitoring.

## Skills Demonstrated
- GRC control assessment
- Healthcare security and HIPAA control mapping
- Evidence validation
- Risk analysis and treatment
- Finding documentation and remediation tracking
- Linux security fundamentals
- Executive reporting

## Author
Kira Wootson
