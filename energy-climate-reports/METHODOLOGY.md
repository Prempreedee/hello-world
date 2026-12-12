# Monthly Energy & Climate Tech Announcements — Methodology

Each report covers announcements by **companies** (plus major government or DFI moves
that directly unlock company deals) in energy and climate tech, published during the
previous calendar month.

## Regions
1. **Southeast Asia**: Thailand, Vietnam, Indonesia, Philippines, Malaysia, Singapore, others
2. **Rest of APAC**: Australia, Japan, South Korea, India, China, Taiwan, Pacific
3. **EU / Europe**: EU member states, plus UK, Norway, Switzerland
4. **North America**: United States and Canada

## Announcement types tracked
- Funding rounds (VC, growth, project finance), IPOs and listings
- M&A and asset acquisitions
- Major project milestones (FID, groundbreaking, COD, contracts, PPAs)
- Partnerships and MoUs between companies
- Policy and DFI moves only when they directly name company deals

## Sectors
Solar, wind, storage and batteries, grids, hydrogen and ammonia, geothermal, nuclear and fusion,
carbon capture, EVs and e-mobility, industrial decarbonization, climate software.

## Signal tags (focus: noteworthy events and weak signals)
- **Noteworthy**: large or market-moving (big rounds, M&A, IPOs, major projects or PPAs, market exits).
- **Weak signal**: small or early, but possibly a sign of a shift (first-of-kind deal, new entrant,
  policy or pricing change, pivot, retreat, new market). Each gets a one-line `signal_note`.
- **Routine**: everything else, kept brief.
Tags and notes are Claude's judgement, not the source's.

## Data and delivery
- Master data: `data/announcements.json`, one object per item, all months, feeding the dashboard
  at https://claude.ai/artifact/Vi3k3Jv3AExu11x7qPKfnD.
- Each month: report `YYYY-MM.md` in this folder, dashboard data update, and an email to the owner.
- Runs on the 1st of each month at 06:23 Bangkok time.

## Rules
- Each item gets a date, the company, what was announced, size where disclosed, and a source link.
- Items that only aggregators report, or where sources conflict, are marked **⚠ verify**.
- Items dated outside the month are left out (or listed under "Context" if relevant).
- File naming: `YYYY-MM.md` for the month covered.
