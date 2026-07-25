# File Integrity Monitoring Validation

- System: pca-clinic-srv01
- Tool: AIDE
- Test: Added an unauthorized configuration file under /etc
- Detected file: /etc/unauthorized-clinic-change.conf
- Detection result: PASS
- AIDE result: Differences found between database and filesystem
- Test artifact removed after validation: Yes
- Control purpose: Detect unauthorized changes to protected system files
- Compliance mapping: HIPAA Security Rule 45 CFR 164.312(c)(1) - Integrity
