
# Microsoft 365 Enterprise IT Administration Lab

## Project Overview

Designed and implemented a simulated enterprise IT environment using Microsoft 365 Business Premium, Microsoft Entra ID, and Microsoft Intune.

This hands-on project demonstrates practical experience in enterprise IT administration, identity and access management (IAM), employee onboarding and offboarding, endpoint security, device compliance, application deployment, and technical troubleshooting.

## Technologies Used

- Microsoft 365 Business Premium
- Microsoft 365 Admin Center
- Microsoft Entra ID
- Microsoft Intune
- Microsoft Defender Antivirus
- Oracle VirtualBox

## Lab Environment

The environment simulates a small organization with eight licensed user accounts and five departmental security groups.

| Department | Security Group |
|---|---|
| Information Technology | SG-IT |
| Finance | SG-Finance |
| Management | SG-Management |
| Operations | SG-Operations |
| Sales | SG-Sales |

## 1. User Account and License Management

Created and managed employee accounts, assigned Microsoft 365 Business Premium licenses, and configured organizational reporting relationships.

![User Management](Screenshots/01-user-management.png)

## 2. Security Groups and Access Management

Created departmental security groups to organize employees and support group-based access management and policy assignments.

![Security Groups](Screenshots/02-security-groups.png)

Configured employee group memberships based on departmental responsibilities.

![Group Membership](Screenshots/03-group-membership.png)

## 3. Role-Based Access Control (RBAC)

Assigned the Helpdesk Administrator role to an IT employee to demonstrate delegated administrative access and the principle of least privilege.

![Helpdesk Administrator](Screenshots/04-helpdesk-administrator.png)

## 4. Password Reset and Helpdesk Operations

Performed an administrative password reset and configured the account to require a password change at the next sign-in.

This simulates a common enterprise IT helpdesk support request.

![Password Reset](Screenshots/05-password-reset.png)

## 5. Exchange Online Shared Mailboxes

Created three departmental shared mailboxes:

- Finance
- IT Support
- Sales

Mailbox creation was completed. Delegated mailbox access and email functionality testing were outside the final validation scope.

![Shared Mailboxes](Screenshots/06-shared-mailboxes.png)

## 6. Employee Offboarding

Simulated employee termination and account offboarding through identity administration.

Activities included:

- Blocking account sign-in
- Revoking active sessions
- Removing security group membership
- Reviewing administrative audit logs

![Employee Offboarding](Screenshots/07-employee-offboarding.png)

## 7. Conditional Access and MFA

Created a Microsoft Entra Conditional Access policy named `CA-Finance-Require-MFA` to require multifactor authentication for targeted Finance users.

The policy was configured in report-only mode to evaluate its behavior before enforcement.

![Conditional Access](Screenshots/08-conditional-access.png)

Used the Conditional Access What If tool to simulate a Windows browser sign-in to Exchange Online and verify that the MFA requirement would apply.

![MFA Policy Testing](Screenshots/09-mfa-policy-testing.png)

## 8. Security Monitoring and Audit Logs

Reviewed Microsoft Entra audit logs to investigate administrative activities, including:

- User account creation
- Password resets
- Account disabling
- Security group membership changes
- Conditional Access policy creation

![Audit Logs](Screenshots/10-audit-logs.png)

Analyzed sign-in logs to identify successful and interrupted authentication attempts and review Conditional Access status.

![Sign-in Monitoring](Screenshots/11-sign-in-monitoring.png)

## 9. Microsoft Intune Device Enrollment

Created a dedicated Windows 11 virtual machine using Oracle VirtualBox to simulate a corporate workstation.

Enrolled the workstation into Microsoft Intune and verified its corporate ownership, primary user, management status, and compliance status.

![Device Enrollment](Screenshots/12-intune-device-enrollment.png)

## 10. Device Compliance Management

Created a Windows compliance policy named `Windows-Corporate-Compliance`.

Verified that the enrolled workstation reported compliance across all seven configured settings.

| Compliance Setting | Reported Status |
|---|---|
| Firewall | Compliant |
| Anti-Spyware | Compliant |
| Antivirus | Compliant |
| BitLocker | Compliant |
| Code Integrity | Compliant |
| Password Requirement | Compliant |
| Secure Boot | Compliant |

![Device Compliance](Screenshots/13-device-compliance.png)

## 11. Remote Application Deployment

Configured Microsoft PowerToys as a required Microsoft Store application in Intune and targeted the IT security group.

![Required Application Assignment](Screenshots/16-required-app-assignment.png)

Verified that PowerToys appeared on the managed Windows workstation.

![Application Deployment](Screenshots/14-application-deployment.png)

## 12. Endpoint Security

Created dedicated endpoint security policies:

- Windows-Corporate-Firewall
- Windows-Corporate-Antivirus

Used PowerShell to independently verify the workstation's local security configuration.

### Windows Firewall Verification

```powershell
Get-NetFirewallProfile | ft Name,Enabled
```

Verified that all three firewall profiles were enabled:

- Domain
- Private
- Public

### Microsoft Defender Verification

```powershell
Get-MpComputerStatus | fl *Enabled
```

Verified that antivirus, antispyware, behavior monitoring, and real-time protection were enabled.

![Endpoint Security Verification](Screenshots/15-endpoint-security-verification.png)

Local security settings were verified successfully. Separate endpoint security policy delivery reports were not fully validated.

## 13. Application Deployment Troubleshooting

Investigated application deployment through the Intune Management Extension logs.

Log directory:

```text
C:\ProgramData\Microsoft\IntuneManagementExtension\Logs
```

Reviewed `AppWorkload.log` to identify application policy processing and PowerToys deployment activity.

This exercise demonstrated practical troubleshooting using endpoint logs rather than relying exclusively on administrative dashboards.

![Intune Log Troubleshooting](Screenshots/17-intune-log-troubleshooting.png)

## Project Results

- Managed eight licensed Microsoft 365 user accounts.
- Created five departmental security groups.
- Configured delegated administrative permissions.
- Simulated employee onboarding and offboarding.
- Configured and evaluated an MFA Conditional Access policy.
- Reviewed authentication and administrative audit logs.
- Enrolled a Windows 11 corporate workstation into Intune.
- Verified seven device compliance settings.
- Configured firewall and antivirus policies.
- Verified local endpoint security using PowerShell.
- Configured remote application deployment and verified application presence.
- Investigated application deployment logs.

## Skills Demonstrated

- Enterprise IT Administration
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Microsoft 365 Administration
- Microsoft Entra ID Administration
- Microsoft Intune Administration
- Mobile Device Management (MDM)
- Endpoint Security
- Device Compliance Management
- Conditional Access and MFA
- Employee Lifecycle Management
- Application Deployment
- Security Log Analysis
- PowerShell
- Technical Troubleshooting

## Author

**Junseo Hu**

University of Alberta — BSc Computing Science
