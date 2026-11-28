# Employee offboarding

**Use when:** HR or a manager reports a departure.

**Goal:** access ends at the right moment, nothing the business needs is lost, and licenses stop billing.

| Departure | When access ends |
|---|---|
| Planned (resignation, retirement) | End of the last shift, unless HR says otherwise |
| Involuntary termination | During the meeting where the employee is told. Coordinate the minute with HR |
| High risk (F&I, accounting, admins, or a hostile exit) | Before the meeting starts |

---

## At the agreed time

Run the standard steps with [`Invoke-UserOffboarding`](https://github.com/MikeRiveira/it-admin-scripts), which works in a fixed order and returns a log for the HR ticket:

```powershell
Invoke-UserOffboarding user@demoauto.test -ConvertMailboxToShared -GrantMailboxAccessTo manager@demoauto.test -WhatIf
Invoke-UserOffboarding user@demoauto.test -ConvertMailboxToShared -GrantMailboxAccessTo manager@demoauto.test |
    Export-Csv offboarding-user.csv -NoTypeInformation
```

It covers:
- [ ] Block sign-in and revoke all sessions
- [ ] Convert the mailbox to shared and give the manager access, so customer conversations aren't lost
- [ ] Remove group memberships
- [ ] Remove licenses, last

Then, by hand:
- [ ] **Disable the DMS user** (or ask the DMS vendor to). This is the step most often forgotten, and the DMS holds the most sensitive data.
- [ ] Disable CRM, lender portals, OEM portals, and any shared logins the person knew. Change those passwords.
- [ ] Remove their MFA methods and any personal devices from MDM.
- [ ] Collect the laptop, phone, keys, fobs and door badge. Wipe and re-image the laptop before reuse.
- [ ] Forward their desk phone extension or voicemail to the manager.

## Within 30 days

- [ ] Ask the manager whether they still need the shared mailbox. If not, remove their access.
- [ ] Check [`Get-SharedMailboxLicense`](https://github.com/MikeRiveira/it-admin-scripts) so the converted mailbox isn't still carrying a license.
- [ ] Close the HR ticket with the offboarding log attached.
