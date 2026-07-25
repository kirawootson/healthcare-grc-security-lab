# ePHI Audit Monitoring Validation

- System: pca-clinic-srv01
- Protected directory: /srv/clinic-records
- Audit key: ephi_access
- Test performed: Created and read a simulated patient record
- Result: PASS
- Evidence observed: PATH, SYSCALL, and PROCTITLE audit events
- Account initiating activity: kiraadmin
- Control purpose: Detect and attribute access to simulated ePHI records
- Compliance mapping: HIPAA Security Rule 45 CFR 164.312(b) - Audit Controls
