# Enterprise IT Support and Active Directory Administration Lab

**Josh Dawodu | December 2026**

A simulated corporate IT environment built in Oracle VirtualBox using Windows Server 2022. The project develops practical experience in IT support, Active Directory, DNS, access management and PowerShell troubleshooting.

## Architecture

![Lab architecture](Diagrams/lab-architecture.png)

## Implementation

- Configured DC01 with static IPv4 addressing and deployed the corporate.test domain.
- Created four departmental OUs, global security groups and fictional employee accounts.
- Configured group-based NTFS Modify and SMB Change permissions for departmental shares.
- Investigated DNS configuration faults and resolved simulated onboarding, account reinstatement, access and offboarding tickets.
- Verified account status, group membership, DNS resolution and share permissions.

## Documentation

- [Technical report (PDF)](Documentation/enterprise-ad-lab-report.pdf)
- [Verification summary](Evidence/verification-summary.txt)
- [Selected original evidence](Evidence/)

## Scope

Single isolated server VM. Employee scenarios were simulated; verification was server-side. No separate domain-joined client or live employee login or end-to-end SMB access was tested.
