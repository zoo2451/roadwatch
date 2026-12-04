# RoadWatch: Spec

## Purpose
City and campus maintenance crews get damage reports by phone, email, and word of mouth, then decide by gut feel what to fix first. RoadWatch puts every report on one map, scores each one so the most dangerous damage rises to the top of the repair queue, and estimates what each repair will cost so a supervisor can see the size of the backlog.

**First version in two sentences:** Click the map to report road or sidewalk damage with its type, severity, size, and traffic level. The app ranks every open report by a priority score and estimates its repair cost.

## Users
- **Primary:** a public-works or facilities maintenance supervisor deciding which crews go where this week. Knows pavement repair methods and roughly what they cost; does not want to do arithmetic for every report.
- **Secondary:** a field inspector or resident submitting reports. Knows where the damage is and can estimate its size with a tape measure; knows nothing about cost or scoring.

## Inputs
| Input | Type | Units / allowed values |
|---|---|---|
| Location | map click | latitude, longitude |
| Damage type | dropdown | Pothole, Pavement crack, Rutting/depression, Sidewalk trip hazard, Blocked drain/culvert, Damaged sign/signal, Bridge/structure defect |
| Severity | whole number | 1 (cosmetic) to 5 (immediate hazard); values outside are clamped |
| Traffic volume | dropdown | Low (local street), Medium (collector), High (arterial) |
| Pothole size | 3 numbers | length, width, depth in inches |
| Crack size | 1 number | length in feet |
| Rutting / sidewalk size | 2 numbers | length, width in feet |
| Notes | text | free text, optional |
| Status | button | reported → inspected → scheduled → repaired |

## Calculations
All constants live at the top of the script with their units.

**Priority score (0–100, whole number):**
```
traffic factor  = 0.6 (Low), 0.8 (Medium), 1.0 (High)
structure factor = 1.25 for Bridge/structure, otherwise 1.0
age bonus       = min(10, days since reported / 3)
priority        = min(100, round(severity / 5 × 90 × traffic factor × structure factor + age bonus))
priority        = 0 if status is repaired
```
Bands: Critical ≥ 75, High ≥ 50, Moderate ≥ 25, Low < 25.

**Repair cost (US dollars):** planning-level unit costs, not bid prices.
| Type | Formula |
|---|---|
| Pothole | $250 mobilization + asphalt tons × $160/ton |
| Pothole asphalt | tons = (L × W × D in³ ÷ 1,728) × 1.2 waste × 145 lb/ft³ ÷ 2,000 lb/ton |
| Crack | $250 + length ft × $1.40/ft (crack sealing) |
| Rutting | $250 + L × W ft² × $3.50/ft² (mill and overlay) |
| Sidewalk | $150 + L × W ft² × $11/ft² (replace concrete panel) |
| Drain / culvert | $600 flat |
| Sign / signal | $450 flat |
| Bridge / structure | $5,000 flat (inspection and temporary repair) |

**Backlog** = sum of repair cost for every report not marked repaired.

## Outputs
- Map marker for each report, colored by priority band (green once repaired), sized by severity.
- Repair queue sorted by priority, highest first; ties broken by oldest first.
- Summary: open reports, critical reports, repaired reports, backlog cost ($).
- Live preview while filling in a report: priority score and cost; for potholes, asphalt needed in tons and pounds.
- CSV export of the queue.

## Screens
1. **Main screen.** Sidebar on the left with the summary, filters (status, type), and the repair queue; map on the right with 8 sample reports on first visit.
2. **New report.** Click the map → a pin drops and a form opens at the top of the sidebar. The size fields change with the damage type. The cost and priority preview updates as you type. Save adds the report; Cancel removes the pin.
3. **Report details.** Click a marker or a queue entry → the map zooms to it and a popup shows its details with buttons to advance status, edit, or delete.

## Platform and structure
Web app: one `index.html` file (HTML, CSS, JavaScript) published with GitHub Pages. The map uses Leaflet with OpenStreetMap tiles. Reports are saved in the browser's localStorage.
```
roadwatch/
  index.html
  spec.md
  AGENTS.md
  prompt-logs/<github-username>.md
```

## Out of scope
- Accounts, logins, or sharing reports between devices (no server).
- Photo uploads.
- Real bid prices or regional cost adjustment.
- Routing crews or optimizing repair order beyond the priority sort.

## Validation plan
Run each case on the deployed page. "Pass" means the app shows exactly the expected value.

### Calculations (known answers)
| # | Input | Expected |
|---|---|---|
| C1 | Pothole 36 × 24 × 4 in | asphalt 0.174 tons (348 lb); cost $278 |
| C2 | Pothole 12 × 12 × 4 in | asphalt 0.029 tons (58 lb); cost $255 |
| C3 | Crack 100 ft | cost $390 |
| C4 | Rutting 10 × 10 ft | cost $600 |
| C5 | Sidewalk 5 × 5 ft | cost $425 |
| C6 | Severity 5, High traffic, new | priority 90 (Critical) |
| C7 | Severity 3, Medium traffic, new | priority 43 (Moderate) |
| C8 | Severity 1, Low traffic, new | priority 11 (Low) |
| C9 | Bridge, severity 4, High traffic, new | priority 90 |
| C10 | Severity 5, High traffic, 30+ days old | priority 100 (capped) |
| C11 | Any report marked repaired | priority 0, green marker, drops out of "Open only" |

### Behavior
- B1: Five open reports with different priorities appear in the queue highest first.
- B2: Backlog equals the sum of the costs of open reports; marking one repaired lowers it by that report's cost.
- B3: Reload the page; every report, status, and edit is still there.
- B4: Filters by status and type show only matching reports, on the map and in the queue.
- B5: Edit a report's size; its cost and the backlog update.
- B6: CSV export opens in Excel with one row per report and the notes column intact, including a note with a comma and a quote mark.

### Trying to break it
- X1: Severity 0, 9, −3, or blank → stored as 1–5, never outside.
- X2: Blank, zero, or negative sizes → cost never below the flat minimum, never NaN or negative.
- X3: Huge sizes (99999 in) → app does not crash; cost shown as a number.
- X4: Notes containing `<script>alert(1)</script>` → shown as text, no alert pops up.
- X5: Click the map twice before saving → only one pin and one report.
- X6: Location permission denied → app still opens, centered on the default location.
- X7: Narrow phone-width window → sidebar and map both usable.

## Team workflow
| Person | Spec sections | Features |
|---|---|---|
| Charlie Wilson (zoo2451, repo owner) | Purpose, Users, Platform and structure, Calculations | Repo setup, map and markers, priority score, cost estimates, summary stats, GitHub Pages deploy |
| Caleb Chandler | Inputs, Outputs, Screens, Out of scope, Validation plan | Report form, edit/delete, status workflow, filters, CSV export, running validation and recording results |

**How we work together**
- Each person writes and commits their own spec sections and features from their own GitHub account.
- Pull before starting; push as soon as a change passes validation.
- Only one of us edits spec.md at a time. Say so in our team chat before starting, and push when done.
- Changes to the Calculations section need both of us to agree first.
- Before each submission, both of us rerun the full validation plan and record the results.
