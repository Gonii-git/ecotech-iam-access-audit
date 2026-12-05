# EcoTech IAM Access Audit

## Project overview
I built a fictional EcoTech domain in a Windows Server 2025 VirtualBox lab to practice identity and access reviews. I created test users, an Active Directory security group, and a folder with group-based permissions. I then identified two simulated access issues, corrected them, and checked the results.

## Lab
- Domain: ecotech.test
- Directory: Active Directory Domain Services
- Test users: Morgan Reed, Jordan Lee, Casey Park
- Access group: Finance-Records-Access
- Protected test folder: C:\EcoTechLab\FinanceRecords

## Access review results

| Finding | Issue | Action | Verification |
| --- | --- | --- | --- |
| 01 | Fictional former employee Morgan Reed had an enabled account | Disabled the account | PowerShell returned Enabled: False |
| 02 | Sales employee Jordan Lee was in the Finance access group | Removed Jordan from the group | Windows Effective Access showed no folder access for Jordan; Finance employee Casey retained read access |

## Evidence and findings
- [Finding 01: Former employee account](finding-01.md)
- [Finding 02: Finance folder access](finding-02.md)
- [Risk register](risk-register.md)
- Screenshots are in the `evidence` folder.

## Scope
This is a self-built lab with fictional people and deliberately created scenarios. Effective Access results are calculated permissions; I did not test interactive sign-in or audit a real company.
