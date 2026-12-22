# Review notes: known faults

Found on 22 December 2026 by running the app at commit `c04a0f0`, at phone, tablet and desktop sizes. Nothing here has been fixed yet. All names and figures in the app are sample data.

Line numbers are for `index.html` at that commit. Fix size: small (a few lines), medium (one feature).

## Fix first: money and safety

- [ ] **1. Pay providers does nothing** (small). Claims and invoices > Claim batches > Mark paid > Pay providers throws an error. The action name `bprov` is used twice, and the booking one (line 1527) runs before the claims one (line 2510). Rename one of them.
- [ ] **2. A family safety concern becomes a refund case** (medium). "Report a problem" with "Safety or behaviour concern" asks what refund the family wants and gives the worker 48 hours to reply. Nothing reaches the company's incident list. It should open an incident straight away.
- [ ] **3. The company view charges 5% for personal care** (small). It has had no contribution since 1 October 2026, and the family view already shows 0%. See the budget rows (line 2372) and `RATEOF` (line 2439).
- [ ] **4. Failed invoices can be approved in one press** (small). The screen says a reason is needed in the note, but "Approve anyway" never asks for one (line 2500).
- [ ] **5. The report clock keeps running** (small). Change an incident from Priority 1 to Not reportable and it still shows "Report in 23 h". The due time is set for P1 and P2 but never cleared (`inccls`, around line 2703).
- [ ] **6. Missing checks block nothing** (medium). A worker with no insurance certificate still passes "Provider details valid". Every worker profile shows "Screening check" and "Insured" badges, whatever is on file (lines 1162 and 1426). Booking never looks at checks (`free`, line 1669).

## Out of date or contradictory

- [ ] **7. Official figures have moved** (small). NDIS cleaning is $64.59 an hour, not $60.10, and yard work is $63.42, not $59.01 (from 1 December 2026). The Support at Home lifetime cap is $140,652.80, not $130,000 (from 20 September 2026).
- [ ] **8. Transport sits under Everyday living** (small). The official service list puts it under Independence, which has a lower contribution (line 804).
- [ ] **9. The registered provider's name is out of date** (medium). `ORGN` (line 2044) and text across the views need to match the current plan.
- [ ] **10. Jamie is self-managed and plan-managed at once** (medium). The app also claims from the NDIA for Jamie. With self-managed funds, the family does that.
- [ ] **11. Views disagree about the same person** (medium). Priya's screening check has 21 days left in one view and runs to 2030 in another. Margaret's spend this quarter is $1,370 or $1,734.
- [ ] **12. No NDIS incident type** (medium). The register only covers the aged care scheme, and half the sample customers are on the NDIS.
- [ ] **13. Sample dates have aged** (small). Budgets are fixed at 7 November 2026 while visits follow today's date. On 22 December, Priya was on leave and booked twice for the same visit.

## Screens

- [ ] **14. The claims table breaks on desktop** (small). Amounts drop to a second line at 1280px and wider. The `.irow` style added for incidents (lines 630 and 631) has five columns, and invoices need six.
- [ ] **15. Rates above the NDIS limit are blocked** (small). Worker sign-up and `psave` (line 1624) stop them, though the message beside them says self-managed families can agree to pay more.
- [ ] **Polish:** nearly every company queue row carries a red "Open" label, so red stops meaning urgent. Pink text on pink in the family and worker views is about 3.8 to 1 contrast and needs 4.5.

## Not checked

- A real phone or tablet
- The live AI chat, which only gave preset answers in testing

Rules and prices change. Check every official figure again before relying on it.
