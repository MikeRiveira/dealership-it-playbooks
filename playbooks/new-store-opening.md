# New store opening

**Use when:** the group acquires a dealership or builds a new rooftop. Start eight weeks before the first day of business; buy-sell deals can close faster, so compress the timeline and start with the long-lead items.

**Goal:** on day one, every employee can sign in, sell, finance and service cars, and the store meets the same security standard as the rest of the group.

| Role | Does |
|---|---|
| IT manager | Owns the plan and the budget |
| Store GM | Headcount, floor plan, department heads |
| Controller | DMS setup, accounting, vendor contracts |
| OEM / brand rep | Factory systems, required hardware, signage screens |

---

## 8 weeks out: long-lead items

- [ ] **Internet:** order a primary fiber circuit and a backup from a different carrier or LTE. Circuits often take 30 to 60 days.
- [ ] **DMS:** sign the store onto the group's DMS contract and request the new company/store number, forms and printer setup.
- [ ] **OEM systems:** request dealer codes and access to the factory parts, warranty and ordering portals, and ask the brand rep for its required hardware list (diagnostic PCs, displays).
- [ ] **Phones:** port the existing numbers or order new ones and plan the call flow (sales, service, parts, after hours).
- [ ] **Site survey:** walk the building with the cabling contractor and mark data drops, Wi-Fi access points, cameras and the network closet.

## 4 weeks out: build

- [ ] **Network:** install the firewall, switches and Wi-Fi from the group standard. Separate networks for staff, guest Wi-Fi, cameras and service-drive equipment.
- [ ] **Domain and email:** add the store's domain (if it has one) to Microsoft 365, then set SPF, DKIM and DMARC and add it to the daily [domain security check](https://github.com/MikeRiveira/domain-security-checker).
- [ ] **Devices:** order and enroll PCs, laptops and iPads in your RMM/MDM (Atera, Apple Business Manager) with the standard naming prefix (e.g. `NEW-PC-01`).
- [ ] **Security baseline:** EDR, patching policy, disk encryption and local admin removal on every device before it leaves the bench.
- [ ] **Printers:** set up deal-jacket and RO printers and test DMS forms on them.

## 2 weeks out: people

- [ ] Get the staff list from HR and the GM, with role and department for each person.
- [ ] Create accounts with the [New hire, day one](new-hire-onboarding.md) playbook, in bulk.
- [ ] Request DMS user setup with role-based permissions. Nobody gets "all access" because it's faster.
- [ ] Book 30-minute sessions for the [security and AI training](https://github.com/MikeRiveira/dealership-security-ai-training) in the first two weeks.

## Day one

- [ ] IT on site from open to close.
- [ ] Each department signs in, prints a test form and posts a test transaction in the DMS.
- [ ] Phones ring to the right departments, after-hours routing works, and the backup internet fails over when the primary is unplugged.
- [ ] The store's paper kit binder (see [DMS outage](dms-outage.md)) is in the office.

## Acquisitions: extra steps

- [ ] Inventory the seller's systems and accounts before closing. Plan to retire, not inherit, anything outside the group standard.
- [ ] Change every shared password and remove the seller's IT vendor's remote access on the day of closing.
- [ ] Confirm who owns historic DMS data and how long it must be kept.
