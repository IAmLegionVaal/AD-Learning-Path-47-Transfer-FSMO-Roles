# AD Learning Path 47 — Transfer FSMO Roles

## Goal
Perform a planned move of the five Active Directory operations master roles from healthy `DC01` to healthy `DC02`.

## Prerequisites
- Both domain controllers online and healthy
- Successful DNS, replication, and `dcdiag` checks
- Current system-state backup
- Documented rollback plan

## Steps
1. Run `netdom query fsmo` and save the current role owners.
2. Open **Active Directory Users and Computers** and connect to `DC02`.
3. Use **Operations Masters** to transfer the RID, PDC, and Infrastructure roles.
4. Open **Active Directory Domains and Trusts**, connect to `DC02`, and transfer the Domain Naming role.
5. Register and open the **Active Directory Schema** console, connect to `DC02`, and transfer the Schema role.
6. Verify the new owners using PowerShell and `netdom`.
7. Recheck replication, domain-controller health, and Windows Time.
8. Create and remove a disposable user to validate normal directory writes.

## Validation
```powershell
Get-ADForest | Select-Object SchemaMaster,DomainNamingMaster
Get-ADDomain | Select-Object PDCEmulator,RIDMaster,InfrastructureMaster
netdom.exe query fsmo
repadmin.exe /replsummary
dcdiag.exe /s:DC01
dcdiag.exe /s:DC02
w32tm.exe /query /status
```

## Evidence
Under `evidence/`, store role ownership before and after, replication and health checks, time status, disposable-user result, event observations, errors/remediation, and final pass/fail status.

## Troubleshooting
- A transfer option is unavailable: confirm the console is connected to the intended target DC and the current role owner is reachable.
- Health checks fail: repair DNS, time, RPC, or replication before retrying.
- Ownership results differ: wait for replication and investigate before any further role changes.

## Security notes
This is a privileged change. Record the operator, timestamp, reason, and rollback plan. Do not combine it with unrelated changes.

## Cleanup
Remove the disposable validation user. Move roles back only through another planned transfer.

## Next activity
`AD-Learning-Path-48-Seize-FSMO-Roles-in-a-Failure-Lab`
