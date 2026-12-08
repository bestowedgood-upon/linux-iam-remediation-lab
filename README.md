# Identity & Access Management Remediation (Linux)

Hands-on Security+ lab: fixing four audit findings for a fictional Lagos microfinance bank on Kali Linux.

## Findings fixed
1. Finance budget readable by every account
2. Leaver account still active
3. Helpdesk had full admin (sudo) rights
4. No audit trail for account and group changes

## What I built
- Named accounts with expiry dates and password ageing
- Role-based groups (`finance`, `helpdesk`) and setgid folder permissions
- POSIX ACL giving helpdesk read-only access
- Targeted sudoers rule instead of full root
- Evidence from `journalctl`

## Result
The intern went from reading the budget to "Permission denied". Helpdesk can set the time but cannot read `/etc/shadow`.

## Full report
[Read the PDF](report/IAM_Remediation_Eko_Microfinance_Bank_Portfolio.pdf)

## Tools
Kali Linux, useradd, chage, chmod, setfacl, visudo, journalctl

> Educational lab project. All organisations, people and data are fictional.