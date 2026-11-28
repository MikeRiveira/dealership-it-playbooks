# Ransomware: the first hour

**Use when:** a ransom note appears, files suddenly have strange extensions, many machines lock up at once, or your endpoint protection reports encryption activity.

**Goal:** stop the spread, protect your backups and evidence, and get the right people involved before anyone makes it worse. Recovery comes later; this playbook covers the first hour.

| Role | Does |
|---|---|
| IT on call | Contains, preserves evidence, leads the technical response |
| IT manager | Incident lead: decisions, insurer, outside help |
| Dealer principal / CFO | Business decisions, approves outside spending |
| Counsel | Privilege, notifications, law enforcement contact |
| Store GMs | Keep staff calm and off affected machines |

---

## First 15 minutes

- [ ] **Isolate, don't power off.** Pull the network cable or disable Wi-Fi on affected machines. Leave them on: memory can hold evidence and sometimes keys.
- [ ] **Tell staff at the affected stores:** don't touch, restart or "fix" anything, and report any other odd screens to IT right away.
- [ ] **Contain from the console.** Use your EDR or RMM to isolate affected endpoints from the network if it supports it.
- [ ] **Protect the backups.** Disconnect any backup device or share that's reachable from the network. Confirm your cloud and immutable backups are untouched, and change the backup console password from a clean device.
- [ ] **Call the incident lead** and start a written timeline: what you saw, when, and every action taken.

## 15 to 60 minutes

- [ ] **Call your cyber insurer's breach hotline** (`[[insurer hotline]]`) before hiring anyone. Most policies require you to use their approved incident response firm and counsel.
- [ ] **Bring in counsel**, ideally through the insurer, so the investigation can be privileged.
- [ ] **Find the scope.** Which stores, servers and accounts? Check the EDR console for the earliest detection, and sign-in logs for unusual admin activity.
- [ ] **Shut the door behind them.**
  - Disable any account you see doing something suspicious.
  - Reset the passwords of domain and Microsoft 365 admins from a clean device, and revoke their sessions.
  - Block the remote-access tools you don't use. Attackers often arrive through an exposed RDP port or a stolen remote-support login.
- [ ] **Preserve evidence.** Photograph the ransom note. Don't delete it, the encrypted files or any logs. Export firewall and sign-in logs before they roll over.
- [ ] **Don't contact the attackers or pay** without counsel, the insurer and the dealer principal agreeing. Payment may be illegal if the group is sanctioned.

## Keep the stores running

- [ ] Switch affected departments to the paper kit from the [DMS outage](dms-outage.md) playbook.
- [ ] Decide with the GMs what customers are told. Keep it short and factual: "We're having a systems issue and are working on it."
- [ ] Staff must not post about it on social media or discuss it with customers, vendors or the press. Send media questions to the dealer principal.

## Notifications (counsel leads)

If customer information such as credit applications, Social Security numbers or driver's licenses may have been accessed, several clocks can start. Counsel decides, but keep these in front of them:

- **State breach laws** in every state where affected customers live. New York and New Jersey both require notice in the most expedient time possible.
- **FTC Safeguards Rule.** Dealers that arrange financing must notify the FTC within 30 days of discovering an event involving unencrypted information of 500 or more consumers.
- **Your DMS vendor, lenders, OEMs and card processor**, whose contracts may require notice.
- **Law enforcement**, such as the FBI field office or ic3.gov, for help and intelligence.

## After the first hour

Hand over to the incident response firm's recovery plan. Typical next steps:
- Rebuild from known-good backups.
- Reset every password.
- Re-image affected endpoints.
- Turn on MFA anywhere it's missing.

When it's over, hold a blameless review and update this playbook.

## Prepare now, not during

- [ ] Insurer hotline, policy number, counsel and IR firm contacts printed in each store's binder
- [ ] Offline or immutable backups, with a restore test in the last 90 days
- [ ] EDR on every server and PC, with isolation tested
- [ ] MFA on email, VPN, remote access, the DMS and backup consoles
- [ ] A one-page contact tree that works without email
