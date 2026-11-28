# DMS outage

**Use when:** sales, F&I, service or parts can't reach the dealer management system (DMS) at one or more stores.

**Goal:** find out in 15 minutes whether the problem is the store, the group or the vendor, keep selling and servicing cars on paper, and re-enter everything cleanly afterwards.

| Role | Does |
|---|---|
| IT on call | Diagnoses, opens the vendor case, posts updates |
| Store GM | Decides when to switch to paper, keeps the floor calm |
| Controller / office manager | Owns the paper forms and the re-entry afterwards |
| Service manager | Runs the drive on paper ROs |

---

## First 15 minutes

- [ ] **Confirm the scope.** Ask one person in each department at the affected store, and one person at another store, to log in.
  - Only one PC down? Treat it as a desktop ticket, not an outage.
  - One store down, others fine? Suspect the store's internet, firewall or VPN. Go to [Store-side checks](#store-side-checks).
  - Every store down? Suspect the vendor or the group's hosted connection. Go to [Vendor-side checks](#vendor-side-checks).
- [ ] **Check the vendor's status page and support line** (`[[DMS vendor status URL]]`, `[[support number]]`). Vendors often know before you do.
- [ ] **Rule out a security incident.** If you also see ransom notes, renamed files or many machines locking up, stop here and switch to [Ransomware: the first hour](ransomware-first-hour.md).
- [ ] **Post the first update** to store managers (template below), even if all you know is "we're looking at it".

## Store-side checks

- [ ] Can the store reach the internet at all? Check another site and a phone on store Wi-Fi.
- [ ] Check the firewall and primary internet circuit in your network dashboard. If the primary is down, confirm failover to the backup circuit (LTE or second ISP) kicked in.
- [ ] If the DMS uses a site-to-site VPN or private circuit, check the tunnel status.
- [ ] Restart the store's DMS gateway, terminal server or thin-client broker if it has one, and only after telling the GM.
- [ ] Still down after 30 minutes? Call the ISP and open a vendor case anyway, so the clock is running on both.

## Vendor-side checks

- [ ] Open a priority case with the DMS vendor and write down the case number and the time.
- [ ] Ask for an estimated time to restore and how often they will update you. Put a reminder in your calendar to chase them at that interval.
- [ ] Check whether connected systems (CRM, menu selling, lender portals, OEM warranty) are also affected, since many pull data from the DMS.

## Switch to paper

The GM decides; IT recommends. Recommend paper as soon as the outage is likely to last more than 30 minutes on a busy day.

- [ ] Hand out the **paper kit** each store keeps in a labeled binder in the office:
  - blank buyer's orders and credit applications
  - paper repair orders and a numbered RO log sheet
  - parts counter tickets
  - a cash and card receipt log
- [ ] Use the lender portals directly in a browser for credit decisions if they're reachable.
- [ ] Number every paper document and keep them in one tray per department, so nothing is lost before re-entry.
- [ ] Don't take photos of credit applications or licenses on personal phones to "save time". That is customer data on an unmanaged device.

## Communication

Send updates every 30 minutes, even with no news. Use Teams, a text group or phone, whichever still works.

> **DMS outage update ([[time]])**
> Affected: [[stores]]. Cause: [[known / being investigated]].
> What to do: [[keep working on paper / log out and wait]].
> Next update by [[time]].

## When it's back

- [ ] Confirm with one user per department per store that they can log in and post.
- [ ] Controller and service manager re-enter paper deals, ROs and tickets in number order. IT stays available for permission or posting errors.
- [ ] Reconcile the card and cash logs against the payment processor.
- [ ] Shred paper credit applications once they're entered and filed according to your records policy.
- [ ] Send the all-clear.

## After action (within one week)

- [ ] Write a short timeline: start, detection, vendor case, workaround, restore.
- [ ] Note what slowed you down (missing paper kits, no backup circuit, unclear decision-maker) and fix one thing.
- [ ] If the vendor missed its support commitment, raise it with your account manager in writing.
