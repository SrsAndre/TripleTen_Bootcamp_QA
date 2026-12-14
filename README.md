# Urban Routes: Web Application Testing (Car Sharing)

Cross-browser web application testing of the **car-sharing feature** of Urban Routes, a web map and route-planning application. This is Project 3 (Sprint 3) of the TripleTen QA Engineer bootcamp.

## Overview

The goal was to test the car-sharing booking flow against its requirements and Figma designs, in two environments. Where requirements and designs disagreed, the requirements took priority.

| Environment | Used for |
|---|---|
| Google Chrome, 800x600 | Layout testing |
| Firefox, 1920x1080 | Layout testing and functional testing |

Layout was checked in both environments. Application logic was checked in one environment only (Firefox 1920x1080), as the brief specified.

## What I did

1. **Layout checklist** for the booking form: spelling, element placement and appearance, the map, and the pop-ups ("Car booked", cancellation confirmation, "Trip cancelled").
2. **Functional checklist** for the "Payment method" and "Add card" windows, built with equivalence class partitioning and boundary value analysis, with positive and negative checks.
3. **Test cases** for the "Book" button logic.
4. **Test cases** for the car booking and cancellation flow.
5. **Test execution and bug reports**: results recorded as Passed / Failed / Blocked, with a Jira bug report for each failure.
6. **Summary and recommendation** (bonus task).

Out of scope by design: field validation and layout of the "Add driver's license", "Payment method" and "Add card" windows (layout only), the free-waiting timer, and the correctness of the distance and time values.

## Results

### 1. Layout checklist (27 checks, two environments)

| Result | Environment 1 | Environment 2 |
|---|---|---|
| Passed | 11 | 18 |
| Failed | 15 | 8 |
| Blocked | 1 | 1 |

Areas covered: initial form state, Personal mode, map, ride options (Casual, Camping, Luxury), "Car booked" pop-up, and the cancellation page. The cancellation confirmation page could not be tested in either environment because the cancellation flow does not work (see below).

### 2. "Payment method" and "Add card" checklist (30 checks, Firefox 1920x1080)

| Section | Checks | Passed | Failed |
|---|---|---|---|
| Payment method window | 6 | 5 | 1 |
| Card number field | 8 | 3 | 5 |
| Code field | 11 | 7 | 4 |
| Number and code combined (button state) | 5 | 2 | 3 |
| **Total** | **30** | **17** | **13** |

### 3. "Book" button: test cases (Firefox 1920x1080)

| ID | Scenario | Status |
|---|---|---|
| t-1 | All required fields filled in | Passed |
| t-2 | Everything filled in except the driver's license | Failed |
| t-3 | Everything filled in except the payment method | Failed |
| t-4 | All fields filled in, then the addresses are deleted | Failed |
| t-5 | Required fields not filled in and addresses deleted | Blocked |

### 4. Booking and cancellation: test cases (Firefox 1920x1080)

| ID | Scenario | Status |
|---|---|---|
| t-1 | Book a car after filling in the From and To fields | Passed |
| t-2 | Cancel the booking | Failed |
| t-3 | Decline the cancellation (keep the booking) | Blocked |

### Summary

| | Count |
|---|---|
| Layout checks | 27 per environment |
| Payment checks | 30 |
| Test cases | 8 |
| Jira bug reports referenced | 35 (project key `AM3G3SX`) |

## Notable findings

- **Cancelling a booking does not work.** This is the most serious bug. It blocks testing of the cancellation confirmation page and of the "keep the booking" case.
- **Card number field:** more than 12 digits and special characters can be entered, spaces are not inserted automatically, and the boundary checks for the `0000` and `9999` groups failed.
- **Code field:** the boundary values `00` and `100` and the input of letters and special characters failed. The "Add" button stays active with fewer than 2 characters.
- **"Add" button state:** it is enabled with invalid card number and/or code values.
- **Card list:** after a card is added, the last 4 digits are not shown.
- **"Book" button logic:** it does not behave as required when the driver's license or payment method is missing, or when addresses are removed after filling in the form.
- **Layout:** many mismatches in the "Car booked" pop-up (text, car model, "Cancel" button, address and cost sections), the "Casual" ride details screen, and map elements. None of them stops the app from working.
- **Cross-browser differences:** the two environments disagreed on many checks, so it was hard to tell which behavior was correct without the requirements.

## Conclusion

The layout bugs are numerous but not critical to how the app works. The functional bugs are serious, especially the cancellation failure, which directly affects the user experience. **My recommendation was not to release the app yet.** The final decision belongs to the product and management team.

## Deliverables

- Google Sheets workbook with four tabs: layout checklist, payment checklist, "Book" button test cases and booking test cases
- Jira project with the bug reports (project key `AM3G3SX`; the board is private, so the bug IDs are listed in the workbook rather than linked here)
- Summary document with conclusions
- Full workbook: [https://docs.google.com/document/d/1hz9bwhHU4A65cFxTAUlY37-AmAhJGfhd/edit]

## Tools and techniques

- **Google Sheets**: checklists and test case documentation
- **Jira**: bug reporting
- **Figma**: design review
- **Google Chrome and Firefox**: cross-browser and cross-resolution testing
- **Techniques**: equivalence class partitioning, boundary value analysis, positive and negative testing, layout testing, functional testing, requirements-based verification

## What I practiced

- Building checklists and test cases from requirements and design files
- Applying equivalence partitioning and boundary analysis to form fields
- Running the same checks across browsers and screen resolutions
- Reporting bugs in Jira and linking them to the failed checks
- Summarizing test results and giving a release recommendation

## Author

**André Martins**: QA Engineer bootcamp graduate, TripleTen
