# Healthcare Server Security Assessment – Executive Summary

## Assessment Overview
An internal security and compliance assessment was performed on the simulated healthcare server pca-clinic-srv01. The server represents a system that stores electronic protected health information (ePHI).

## Scope
- User and privileged-access controls
- Network and remote-access security
- Audit logging and monitoring
- Patch and vulnerability management
- File-integrity and malware protection

## Results
- Lynis hardening index: 66
- Security tests performed: 262
- Controls assessed: 8
- Controls operating effectively: 8
- Valid findings remediated: 2
- False positives validated and closed: 1
- Critical open findings: 0

## Key Improvements
- Restricted simulated ePHI access using least privilege
- Enforced SSH key authentication and disabled unnecessary forwarding
- Implemented audit logging for patient-record activity
- Enabled automatic security updates
- Implemented file-integrity and malware monitoring
- Added automated SSH brute-force protection

## Residual Risk
Residual risk remains moderate for unauthorized ePHI access and malware because technical controls cannot completely eliminate credential compromise or malicious-code risk. Continued monitoring and periodic control testing are required.

## Recommendations
- Review security logs and alerts regularly
- Perform quarterly access reviews
- Repeat vulnerability and configuration assessments quarterly
- Test file-integrity and malware controls periodically
- Review residual risks with the designated risk owner

## Overall Conclusion
The assessed controls are operating effectively for the current lab scope. No critical unresolved risks were identified. Continued monitoring and periodic reassessment are recommended.

Prepared by: Kira Wootson
Role: GRC Analyst – Healthcare Security Lab
Assessment date: July 25 2026
