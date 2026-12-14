# Urban Lunch: Mobile App Testing (Android)

Manual testing of **Urban Lunch**, an Android food-ordering app, on an emulator. This is Project 5 (Sprint 5) of the TripleTen QA Engineer bootcamp.

## Overview

Urban Lunch lets customers order food from different restaurants in the city and collect the order at a pickup point. The user selects a pickup point, chooses one or more dishes, confirms the order, follows its progress, receives it and rates it.

The development team delivered the first version of the app. I analyzed the requirements, designed a layout checklist and a functional checklist, tested the app on an emulator, and reported every failure as a bug in Jira.

## Test environment

| Item | Details |
|---|---|
| Platform | Android |
| Device | Pixel 5 emulator (Android Studio) |
| Build | APK installed on the emulator |
| Reference material | Requirements document (focus areas highlighted) and Figma layouts; where they differed, the requirements took priority |
| Bug tracking | Jira (project key `AM3G5S`) |

## Scope

The checklists cover the full order flow, one screen at a time:

1. Pickup point selection
2. Dish selection
3. Dish information
4. Order confirmation
5. Order tracking (pickup)
6. Order delivered
7. Order rating and thank-you message

## Test design

- **Layout checklist** (46 checks): elements, text, colors, placement and appearance of each screen, compared against the requirements and Figma layouts.
- **Functional checklist** (60 checks): selecting and deselecting pickup points, the dish counter (add, remove, limits), navigation between steps and error messages, order total and delivery fee, and automatic screen updates.
- **Interruption scenarios** for the main screens: an incoming message notification, answering a phone call, low battery, and plugging in the charger. The screen should keep its state in each case.
- **Positive and negative checks**, for example advancing without a pickup point or without any dishes, and holding the "+" and "-" buttons at the counter limits.

Each check records its ID, title, steps, expected result, actual result, status and a link to the bug report.

## Results

| Checklist | Checks | Passed | Failed |
|---|---|---|---|
| Layout | 46 | 38 | 8 |
| Functionality | 60 | 59 | 1 |
| **Total** | **106** | **97** | **9** |

Every failed check has a Jira bug report (`AM3G5S-1` to `AM3G5S-9`).

### Bugs found

| Bug | Screen | Check | Problem |
|---|---|---|---|
| AM3G5S-1 | Pickup point selection | Drop-down has rounded corners | Drop-down list has straight corners |
| AM3G5S-2 | Dish information | List of restaurants below the ingredients | Information overlaps in the list |
| AM3G5S-3 | Order tracking | List of dishes with remaining preparation and delivery time | The restaurant name is shown instead of the remaining time |
| AM3G5S-4 | Order tracking | Order total labeled "total" | The label reads "Geral" |
| AM3G5S-5 | Order tracking | Delivery time labeled "Prazo de entrega" | The label is in Spanish: "Tiempo de entrega" |
| AM3G5S-6 | Order delivered | Map with the route from point A to point B | The map is zoomed in compared with the design |
| AM3G5S-7 | Order delivered | Message "Adquira pelo seguinte endereço:" | The message reads "Receba-o no seguinte endereço:" |
| AM3G5S-8 | Order delivered | "Recebi o pedido" button | The button text is in Spanish: "Recibí el pedido" |
| AM3G5S-9 | Order confirmation | Total includes dishes plus delivery fee | **The total only sums the dishes; the delivery fee is not included** |

## Conclusion

The app works well. Users can choose pickup points, pick any dishes in any quantity, follow the order and complete it. The one functional bug is in the order total: it leaves out the delivery fee. It does not affect the user's flow, but it could cost the company money over time, so **I recommended fixing it before release.** The layout issues (wording, a few Spanish texts, differences from the design) do not hurt the user experience.

## Deliverables

- Google Sheets workbook with two checklists, layout and functionality, with expected and actual results, statuses and bug links
- Jira project with the nine bug reports (the board is private, so the bug IDs are listed in the workbook rather than linked here)
- Test report with conclusions
- Full workbook: [https://docs.google.com/document/d/1FcPuLBJC9FjozKyDzNjsL5kgu-pGOn5S/edit]

## Tools and techniques

- **Android Studio** with a **Pixel 5 emulator** and the app **APK**
- **Figma**: design review
- **Jira**: bug reporting
- **Google Sheets**: checklists
- **Techniques**: mobile functional testing, layout (UI) testing, interruption testing, positive and negative testing, requirements-based verification

## What I practiced

- Setting up an Android emulator and installing an APK
- Turning requirements and design files into checklists
- Testing a mobile app against interruptions such as calls, notifications and battery changes
- Spotting localization problems (mixed Portuguese and Spanish text)
- Writing bug reports and summarizing test results with a release recommendation

## Author

**André Martins**: QA Engineer bootcamp graduate, TripleTen
