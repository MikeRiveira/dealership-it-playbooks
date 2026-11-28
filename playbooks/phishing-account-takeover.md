# Suspicious email and account takeover

**Use when:**
- someone clicked a link or opened an attachment they now doubt
- someone entered a password on a page that turned out to be fake
- someone approved an MFA prompt they didn't start
- a mailbox is sending mail its owner didn't write.

**Goal:** cut off the attacker, find out what they touched, and stop the classic dealership follow-up: a fake payoff or wire request sent from a real employee's mailbox.

| Role | Does |
|---|---|
| IT on call | Locks the account, investigates, cleans up |
| The affected employee | Reports quickly and honestly (no blame) |
| Controller | Holds any pending wires or payoffs until cleared |

---

## First 15 minutes

- [ ] **Thank the reporter.** Fast reporting is the whole defense, and blaming people teaches them to stay quiet next time.
- [ ] **Did they enter a password or approve an MFA prompt?**
  - No, they only clicked: check the device with your EDR, then delete the email for everyone (next step).
  - Yes: continue with every step below.
- [ ] **Reset the password and revoke all sessions** for the account, so stolen session tokens stop working too.
- [ ] **Check MFA methods.** Remove any phone or authenticator app the user didn't add themselves. Attackers often register their own.
- [ ] **Tell the controller** to hold any wire, payoff or vendor bank change requested by email in the last 72 hours until verified by phone at a known number.

## Find what they touched

- [ ] **Forwarding and inbox rules.** Run [`Get-ExternalForwarding -Mailbox user@demoauto.test`](https://github.com/MikeRiveira/it-admin-scripts). Delete any rule the user didn't create; common ones move mail with "invoice", "payoff" or "wire" to RSS Feeds or Archive.
- [ ] **Sign-in logs.** Look for sign-ins from unfamiliar countries or hosting providers, and note the first one. That's when the clock started.
- [ ] **Sent items and deleted items.** Look for mail the user didn't write, especially to customers, lenders and vendors.
- [ ] **App consents.** Remove any app the user "allowed" to read their mailbox.
- [ ] **Shared files.** Check for new sharing links on OneDrive files.

## Clean up

- [ ] Purge the phishing email from every mailbox (Microsoft Defender Threat Explorer, or a Purview content search and purge) and block the sender and URL.
- [ ] If the attacker sent mail from the account, send a short note to the people they wrote to: "Please ignore the email from [[name]] on [[date]] about [[topic]]. It was not sent by us."
- [ ] If customer data was in the mailbox and the attacker had access, follow the notification steps in [Ransomware: the first hour](ransomware-first-hour.md#notifications-counsel-leads) with counsel.

## After action

- [ ] Add the lure to your next security awareness session, without naming the employee.
- [ ] Run `Get-MfaGap -IncludeWeak` and close the gaps you find.
- [ ] Check that DMARC is at `quarantine` or `reject` for every domain you own, so attackers can't spoof you either.
