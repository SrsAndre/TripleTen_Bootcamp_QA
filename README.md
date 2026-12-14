# QA Engineer Bootcamp Projects (TripleTen)

This repository collects the projects I completed during the **QA Engineer bootcamp at [TripleTen](https://tripleten.com/)**. The course has nine sprints, and each one ends with a hands-on project that is reviewed by a mentor.

The projects follow the work of a QA engineer from start to finish: regression testing, test design, web, API and mobile testing, working with logs and databases, and test automation. Most of them use the same fictional products (Urban Routes, Urban Grocers and Urban Lunch), so each project builds on the previous one.

Each project has its own write-up: the task, the approach, the results and the lessons learned. The write-ups are on `main`, and each project also has its own branch.

## Projects

| # | Project | Write-up | Branch |
|---|---|---|---|
| 1 | [Regression testing of Urban Routes](#1-regression-testing-of-urban-routes) | [`project_1_regression_testing.md`](./project_1_regression_testing.md) | [`Project_Sprint_01`](https://github.com/SrsAndre/TripleTen_Bootcamp_QA/tree/Project_Sprint_01) |
| 2 | [Test design for the "Add driver's license" form](#2-test-design-for-the-add-drivers-license-form) | [`project_02_test_design.md`](./project_02_test_design.md) | [`Project_02`](https://github.com/SrsAndre/TripleTen_Bootcamp_QA/tree/Project_02) |
| 3 | [Web application testing: car sharing](#3-web-application-testing-car-sharing) | [`project_03_web_app_testing.md`](./project_03_web_app_testing.md) | [`Project_Sprint_03`](https://github.com/SrsAndre/TripleTen_Bootcamp_QA/tree/Project_Sprint_03) |
| 4 | [API testing of Urban Grocers](#4-api-testing-of-urban-grocers) | [`project_04_api_testing.md`](./project_04_api_testing.md) | [`Project_Sprint_04`](https://github.com/SrsAndre/TripleTen_Bootcamp_QA/tree/Project_Sprint_04) |
| 5 | [Mobile app testing: Urban Lunch](#5-mobile-app-testing-urban-lunch) | [`project_05_mobile_app_testing.md`](./project_05_mobile_app_testing.md) | [`Project_Sprint_05`](https://github.com/SrsAndre/TripleTen_Bootcamp_QA/tree/Project_Sprint_05) |
| 6 | [Log analysis in the console and SQL queries](#6-log-analysis-in-the-console-and-sql-queries) | [`project_06_console_and_SQL.md`](./project_06_console_and_SQL.md) | [`Project_Sprint_06`](https://github.com/SrsAndre/TripleTen_Bootcamp_QA/tree/Project_Sprint_06) |
| 7 to 9 | Test automation and final project | See the note below | n/a |

### 1. Regression testing of Urban Routes

I ran a set of 24 prepared test cases against Urban Routes, a web map and route-planning app, and marked each one as passed or failed. 18 passed and 6 failed. For every failure I wrote a bug report with steps, expected and actual results, and a priority. **Skills:** manual regression testing, bug reporting, priority classification.

### 2. Test design for the "Add driver's license" form

I analyzed the requirements of the car-sharing feature and designed tests for the first name, last name and date of birth fields. For each field I defined equivalence classes, boundary values and positive and negative test values. I then wrote 9 test cases for the first name field. **Skills:** equivalence partitioning, boundary value analysis, test case writing.

### 3. Web application testing: car sharing

I tested the car-sharing booking flow in two browser and resolution combinations (Chrome and Firefox). I built a layout checklist, a payment form checklist and test cases for the "Book" button and the booking flow. I found 35 bugs, reported them in Jira, and wrote a release recommendation. **Skills:** cross-browser testing, checklists, Jira, test reporting.

### 4. API testing of Urban Grocers

I tested the new back-end endpoints for users, kits, products and delivery cost with Postman, using 65 test cases built from the API documentation. 14 failed, mostly because the API accepts wrong data types and `null` values and returns wrong prices at the limits. Each failure was reported in Jira. **Skills:** REST API testing, Postman, status code and response verification.

### 5. Mobile app testing: Urban Lunch

I tested Urban Lunch, an Android food-ordering app, on a Pixel 5 emulator in Android Studio. I wrote 106 layout and functional checks, including interruption scenarios such as calls, notifications and low battery. I reported 9 bugs, the main one being an order total that leaves out the delivery fee. **Skills:** mobile testing, emulators, layout and functional testing.

### 6. Log analysis in the console and SQL queries

I searched server logs from the Linux console with `grep` and `awk` to find requests from an IP range and to isolate `400` and `500` errors from the day of a bug. I then wrote PostgreSQL queries to check fleet size, the price coefficient and trips per company in a taxi database. **Skills:** Linux console, log analysis, SQL (`JOIN`, `GROUP BY`, `HAVING`, `CASE`).

## Note on projects 7, 8 and 9

The projects from **sprints 7, 8 and 9** (introduction to test automation, web application test automation and the final project) are not in this repository. They are in a **TripleTen repository**:

https://github.com/SrsAndre/QA-Brazil_Python_Automation

## Tools and techniques used across the projects

| Area | Tools and techniques |
|---|---|
| Test design | Checklists, test cases, equivalence partitioning, boundary value analysis |
| Manual testing | Regression, functional, layout, cross-browser and mobile testing |
| API testing | Postman, apiDoc, HTTP status codes |
| Mobile | Android Studio, Pixel 5 emulator, APK |
| Bug tracking | Jira, Google Sheets |
| Console and data | Linux (`grep`, `awk`, SSH), PostgreSQL |
| Design review | Figma |

## About the bootcamp projects

The applications and data used in these projects belong to TripleTen's training environments. They are fictional products created for teaching, so no real systems or customers are involved. Private Jira boards and temporary test servers are not linked; the bug IDs are listed in each project's write-up instead.

## Author

**André Martins**: QA Engineer bootcamp graduate, TripleTen
