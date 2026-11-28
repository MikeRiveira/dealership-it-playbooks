# Dealership IT Playbooks

**Step-by-step runbooks for the IT events every multi-store dealership group eventually faces:** the DMS going down on a Saturday, a ransomware note on a service-drive PC, an employee clicking a fake lender email, a new rooftop opening in six weeks, and the steady flow of new hires and departures.

Each playbook is a checklist you can follow under pressure. It says who does what, in what order, and what to tell the stores.

> I wrote these from my work as IT Manager for a dealership group with stores across New York and New Jersey. The public version uses a fictional company, **Demo Auto Group**. No real company, vendor contract, phone number or person appears here.

---

## The playbooks

| Playbook | Use it when | Time to read |
|---|---|---|
| [DMS outage](playbooks/dms-outage.md) | Sales, F&I or service can't reach the dealer management system | 5 min |
| [Ransomware: the first hour](playbooks/ransomware-first-hour.md) | A ransom note appears, files are renamed, or many machines lock up at once | 6 min |
| [Suspicious email and account takeover](playbooks/phishing-account-takeover.md) | Someone clicked a link, entered a password, or a mailbox is sending odd mail | 5 min |
| [New store opening](playbooks/new-store-opening.md) | The group acquires or builds a rooftop, about 8 weeks out | 8 min |
| [New hire, day one](playbooks/new-hire-onboarding.md) | HR sends a start date | 4 min |
| [Employee offboarding](playbooks/employee-offboarding.md) | HR or a manager reports a departure, planned or not | 4 min |

There is also a [blank playbook template](templates/playbook-template.md) for writing your own.

## How they're written

- **Checklists first.** Every playbook opens with the first 15 minutes, because that's when people panic and skip steps.
- **Roles, not names.** "IT on call", "store GM" and "controller" instead of people, so the playbooks survive staff changes.
- **Dealership reality.** They cover what generic IT runbooks miss: deal jackets, lender portals, the service drive, DMS vendor support, OEM systems and the FTC Safeguards Rule.
- **Linked to tools.** Where a step can be automated, it points to a script, such as [`Invoke-UserOffboarding`](https://github.com/MikeRiveira/it-admin-scripts) or [`Get-ExternalForwarding`](https://github.com/MikeRiveira/it-admin-scripts).

## Using them at your group

1. Fork or download the repo.
2. Replace the role names and contact placeholders (written as `[[like this]]`) with your own.
3. Print the outage and ransomware playbooks and keep them at each store. If the network is down, the copy on SharePoint is no help.
4. Run a 30-minute tabletop exercise with each one at least once a year.

These are operational checklists, not legal advice. Breach-notification duties depend on your state, the data involved and your contracts, so involve counsel and your cyber insurer early.

## Related projects

- [IT Admin Tools for Microsoft 365](https://github.com/MikeRiveira/it-admin-scripts): PowerShell for licenses, MFA gaps, mail forwarding and offboarding
- [Dealership IT Security & AI Training](https://github.com/MikeRiveira/dealership-security-ai-training): staff training that pairs with these playbooks
- [Domain Security Checker](https://github.com/MikeRiveira/domain-security-checker): daily SPF, DKIM and DMARC checks

## License

[CC BY 4.0](LICENSE): use and adapt them freely, with credit.
