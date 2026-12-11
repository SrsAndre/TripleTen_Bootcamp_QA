# Urban Routes: Regression Testing

Manual regression test of **Urban Routes**, a web map and route-planning application. This is Project 1 (Sprint 1) of the TripleTen QA Engineer bootcamp.

## Overview

Urban Routes builds routes between two points and calculates travel time and cost for different transport types. The interface has "From" and "To" address fields, three modes (Optimal, Flash, Personal) and icons for the transport types (own car, walking, taxi, bike, scooter, car sharing).

The QA team had already prepared the test cases. My job was to:

1. Execute every test case against the application.
2. Set a status for each one (Passed / Failed).
3. Write a bug report for every failed case and link it back to the test case.

## Scope

The 24 test cases cover the map and its controls:

| Area | Test cases |
|---|---|
| Map navigation (scroll, zoom) | CASO-1, CASO-2 |
| Non-clickable area and city labels | CASO-3, CASO-4 |
| "From" / "To" fields (selection, search, address pins, clearing) | CASO-5 to CASO-10 |
| Map objects (3D objects, buildings, metro stations, landmarks, parks) | CASO-11, CASO-16 to CASO-19 |
| View modes (full screen, Terrain, Satellite) | CASO-12 to CASO-15 |
| Place information panel | CASO-20, CASO-21 |
| Street View | CASO-22, CASO-23 |
| App logo / app information | CASO-24 |

## Results

| Status | Count |
|---|---|
| Passed | 18 |
| Failed | 6 |
| **Total** | **24** |

### Bugs found

| Bug ID | Title | Failed test case | Priority |
|---|---|---|---|
| UBUG_01 | The "To" field does not perform a search (the list of metro stations is not displayed) | CASO-6 | Critical |
| UBUG_02 | The address pin does not appear after entering an address in the "From" field; the map does not zoom to the pin | CASO-7 | Critical |
| UBUG_03 | The address pin is not removed after clearing the "From" field; the map zooms out instead | CASO-9 | Major |
| UBUG_04 | The address pin is not removed after clearing the "To" field; the map zooms out instead | CASO-10 | Major |
| UBUG_05 | The park icon is not displayed when zooming in on a park | CASO-19 | Minor |
| UBUG_06 | App information is not displayed when clicking the app logo | CASO-24 | Trivial |

By priority: 2 Critical, 2 Major, 1 Minor, 1 Trivial.

### Example bug report

**UBUG_03: The address pin is not removed after clearing the "From" field**

- **Steps to reproduce:**
  1. Open the Urban Routes app.
  2. Click the cross (x) in the "From" field (with an address already entered).
- **Expected result:** The field is empty, the previously entered address is removed, and the corresponding pin disappears from the map.
- **Actual result:** The field is emptied and the address is removed, but the pin stays on the map and the map zooms out.
- **Priority:** Major

## Deliverables

- Completed test cases with status and linked bug IDs (`Test cases` sheet)
- Six bug reports with ID, title, steps, expected and actual result, and priority (`Bug reports` sheet)
- Full spreadsheet: [`Urban Routes - Sprint 1.xlsx`](./Urban%20Routes%20-%20Sprint%201.xlsx) *(add the exported file to the repo and adjust this link)*

## Tools and techniques

- **Google Sheets**: test case execution and bug tracking
- **Google Chrome** (latest version): test environment
- **Techniques**: regression testing, manual functional testing, bug reporting, severity/priority classification

## What I practiced

- Executing pre-written test cases and comparing expected and actual results
- Writing clear, reproducible bug reports
- Classifying defects by priority (Blocker, Critical, Major, Minor, Trivial)
- Linking failed test cases to their bug reports for traceability

## Author

**André Martins**: QA Engineer bootcamp graduate, TripleTen
