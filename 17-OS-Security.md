
# Operating System Security

## 1. What is OS Security?

OS security protects operating system resources, user accounts, applications, and system data from unauthorized access and malicious activity.

## 2. Important Security Concepts

### Authentication
Verifies the identity of a user.

### Authorization
Controls what resources a user can access.

### Access Control
Defines permissions for users and processes.

### Least Privilege
Provides only the minimum permissions needed.

### Encryption
Protects information by converting it into an encoded form.

### Auditing
Records and reviews system activities.

### Patch Management
Keeps operating systems updated to address vulnerabilities.

## 3. Common OS Security Threats

- Malware
- Ransomware
- Rootkits
- Unauthorized Access
- Privilege Escalation
- Brute-Force Attacks
- Misconfigured Permissions

## 4. Important Security Mechanisms

- Windows Defender
- Windows Firewall
- Linux UFW
- SELinux
- AppArmor
- Multi-Factor Authentication
- File Permissions

## 5. Important Linux Security Commands

whoami
id
sudo
chmod
chown
ufw status
last
journalctl

## 6. Important Windows Security Tools

- Windows Security
- Windows Defender Firewall
- Event Viewer
- Local Security Policy
- Windows Update
- BitLocker

## 7. Practical SOC Example

Scenario: Multiple failed login attempts are detected.

Investigation:

1. Check authentication logs.
2. Identify the affected account.
3. Review timestamps and source information.
4. Look for suspicious login activity.
5. Check for successful logins after failures.
6. Escalate according to the incident response procedure.

## 8. Security Best Practices

- Enable MFA.
- Use strong passwords.
- Apply security patches.
- Disable unnecessary services.
- Restrict administrator access.
- Monitor system logs.
- Use endpoint protection.
- Review user permissions.

## 9. Interview Questions

1. What is OS security?
2. What is privilege escalation?
3. What is a rootkit?
4. What is least privilege?
5. What is a firewall?
6. Why are system logs important?
7. How do you investigate suspicious processes?
8. How do you identify unauthorized accounts?

## Key Takeaway

Operating system security protects systems through access control, monitoring, updates, and security policies.
