# Urban Routes: Test Design for the "Add Driver's License" Form

Test design project for the **car-sharing feature** of Urban Routes, a web map and route-planning application. This is Project 2 (Sprint 2) of the TripleTen QA Engineer bootcamp.

## Overview

Based on the feature requirements for car sharing, I designed tests for the **"Add driver's license"** form. This sprint covers **test design and documentation only**: the tests were prepared, not executed.

The work has two parts:

1. **Equivalence classes and boundary values** for three fields: *First name*, *Last name* and *Date of birth*, with test values for both positive and negative scenarios.
2. **Test cases** written from those test values for the *First name* field.

## Techniques applied

- **Requirements analysis**: extracting field rules from the feature requirements
- **Equivalence class partitioning**: valid and invalid classes for each field
- **Boundary value analysis**: values just below, on and just above each limit
- **Positive and negative scenarios**: invalid values are also split into classes
- **Test case writing**: ID, name, precondition, numbered steps and expected result

## Part 1: Equivalence classes and boundary values

### First name and Last name

Both fields follow the same rules: **2 to 14 characters**. The same classes were defined for each, using the same patterns with different values.

| Equivalence class | Type | Example value | Boundary values |
|---|---|---|---|
| 2 to 14 characters | Positive | `Anna Peter` (10 chars) | 1, 2, 3, 13, 14 and 15 characters |
| Fewer than 2 characters | Negative | `A` (1 char) | 1, 2 and 3 characters |
| More than 14 characters | Negative | `Anna Petter Silv` (16 chars) | 13, 14 and 15 characters |
| Latin letters | Positive | `Anna` | n/a |
| Empty field | Negative | 0 characters | n/a |
| Contains a number | Negative | `Anna 31` | n/a |
| Non-Latin alphabet | Negative | `伟 俊` | n/a |
| Contains a space | Positive | `Anna Petter` | n/a |
| Contains a hyphen | Positive | `Anna-Petter` | n/a |
| Contains special characters | Negative | `Anna&*` | n/a |

### Date of birth

The sheet defines 9 classes. The format is `dd.mm.yyyy` and the date used as "today" is 01.07.2023.

| Equivalence class | Type | Example value | Boundary values |
|---|---|---|---|
| Correct format (`dd.mm.yyyy`) | Positive | `29.10.1998` | `31.12.1879`, `01.01.1880`, `02.01.1880`, `30.12.2006`, `31.12.2006`, `01.01.2007` |
| Digits only | Positive | `15.07.2001` | `31.12.1879`, `01.01.1880`, `02.02.1880` |
| Empty field | Negative | 0 characters | n/a |
| Contains symbols | Negative | `11.05.2002@` | n/a |
| Contains spaces | Negative | `02 02 1996` | n/a |
| Date in the past | Positive | `10.05.2000` | `30.06.2023`, `01.07.2023`, `02.07.2023` |
| Today's date | Positive | `01.07.2023` | n/a |
| Date in the future | Positive | `02.07.2023` | `02.07.2023` |
| Leap year | Negative | `01.05.2024` | `01.05.2024` |

## Part 2: Test cases for the "First name" field

Preconditions for every case: the car-sharing order form is open.

Steps for every case:
1. Click the **"Add driver's license"** button.
2. Fill in the **First name** field with the test value.
3. Remove focus from the field by clicking outside it.

| ID | Test case | Test value | Expected result |
|---|---|---|---|
| t-1 | The field accepts names with 2 characters | `Su` | No error message in the field |
| t-2 | The field accepts names with 10 characters | `Suzane Pet` | No error message in the field |
| t-3 | The field accepts names with 14 characters | `Suzane Peteers` | No error message in the field |
| t-4 | The field rejects names with 16 characters | `Anna Petter Silv` | Red error message: "Insira um nome correto." |
| t-5 | The field rejects names with 1 character | `S` | Red error message: "Insira um nome correto." |
| t-6 | The field rejects names containing numbers | `Suzane 31` | Red error message: "Insira um nome correto." |
| t-7 | The field rejects an empty value | *(empty)* | Red error message: "Insira um nome correto." |
| t-8 | The field rejects special characters | `Suzane$#%` | Red error message: "Insira um nome correto." |
| t-9 | The field accepts names with a hyphen | `Suzane-Peter` | No error message in the field |

The cases cover both sides of each limit (1 and 2 characters, 14 and 16 characters), one value inside the valid range (10 characters), and the negative classes (numbers, empty, special characters) and positive classes (hyphen).

## Deliverables

- `Equivalence classes` sheet: classes, boundaries, test values and positive/negative classification for three fields
- `Test cases` sheet: 9 documented test cases for the "First name" field
- Full spreadsheet: [`Urban Routes - Sprint 2.xlsx`](./Urban%20Routes%20-%20Sprint%202.xlsx) *(add the exported file to the repo and adjust this link)*

## Tools

- **Google Sheets**: test design documentation
- **Feature requirements (PDF)**: source for the field rules

## What I practiced

- Reading requirements and turning them into testable rules
- Partitioning inputs into equivalence classes and choosing representative values
- Applying boundary value analysis around each limit
- Writing structured, reproducible test cases with clear expected results

## Author

**André Martins**: QA Engineer bootcamp graduate, TripleTen
