# Urban Grocers: API Testing

Manual API testing of the new back-end features of **Urban Grocers**, an online grocery ordering application. This is Project 4 (Sprint 4) of the TripleTen QA Engineer bootcamp.

## Overview

The developers added new functionality to the Urban Grocers API and handed a new version over for testing. I analyzed the back-end requirements and the API documentation (apiDoc), designed the tests, executed them in **Postman**, and reported the failures as bugs in **Jira**. Authorization was out of scope.

## Scope

| Area | Endpoint | What was verified |
|---|---|---|
| Users | `POST /api/v1/users` | Field validation for first name, e-mail, phone, address and comment |
| Kits | `POST /api/v1/kits`, `DELETE /api/v1/kits/{id}` | Creating a kit, data types, deleting with and without an ID |
| Products in a kit | `POST /api/v1/kits/{id}/products` | Adding products, data types, the limit of 30 products per kit |
| Delivery (Order and Go) | `POST /order-and-go/v1/delivery` | Delivery time window, items per order, order weight, delivery cost |

## Test design

- **Equivalence classes and boundary values** for every validated parameter (length, type, empty, `null`, special characters, limits)
- **Positive and negative cases**, checking both the HTTP status code and, for delivery, the calculated `hostDeliveryCost`
- Each test case has an ID, title, steps, request body, expected result, actual result, status and a link to the bug report

## Results

| Section | Test cases | Passed | Failed |
|---|---|---|---|
| Add a user | 25 | 25 | 0 |
| Create and delete a kit | 5 | 4 | 1 |
| Add products to a kit | 7 | 5 | 2 |
| Delivery: time window | 8 | 4 | 4 |
| Delivery: items per order | 11 | 7 | 4 |
| Delivery: order weight | 9 | 6 | 3 |
| **Total** | **65** | **51** | **14** |

Every failure has a Jira bug report (project key `AM3G4S`).

### Parameters covered in the "Add a user" tests

| Field | Values tested |
|---|---|
| First name | empty, 1, 3, 14 and 16 characters, special characters |
| E-mail | 4, 6, 49 and 51 characters |
| Phone | 9, 11 and 13 characters, a leading `-`, empty |
| Address | empty, 4, 6, 49 and 51 characters, special characters |
| Comment | empty, 23 and 25 characters |

### Bugs found

| Endpoint | Test case | Expected | Actual |
|---|---|---|---|
| `POST /api/v1/kits` | `cardId` sent as a string | 400 Bad Request | 201 OK |
| `POST /api/v1/kits/{id}/products` | product `id` sent as a string | 400 Bad Request | 200 OK |
| `POST /api/v1/kits/{id}/products` | `quantity` sent as a string | 400 Bad Request | 200 OK |
| `POST /order-and-go/v1/delivery` | `deliveryTime` outside the allowed window | 400 Bad Request | 200 OK |
| `POST /order-and-go/v1/delivery` | `deliveryTime` = 23 | 400 Bad Request | 200 OK |
| `POST /order-and-go/v1/delivery` | `deliveryTime` = `null` | 400 Bad Request | 200 OK |
| `POST /order-and-go/v1/delivery` | `deliveryTime` sent as a string | 400 Bad Request | 200 OK |
| `POST /order-and-go/v1/delivery` | `productsCount` = `null` | 400 Bad Request | 200 OK |
| `POST /order-and-go/v1/delivery` | `productsCount` = 9 (boundary) | `hostDeliveryCost` = 3 | `hostDeliveryCost` = 5 |
| `POST /order-and-go/v1/delivery` | `productsCount` = 16 | 400 Bad Request | 200 OK, cost 5 |
| `POST /order-and-go/v1/delivery` | `productsCount` sent as a string | 400 Bad Request | 200 OK, cost 5 |
| `POST /order-and-go/v1/delivery` | `productsWeight` = `null` | 400 Bad Request | 200 OK, cost 3 |
| `POST /order-and-go/v1/delivery` | `productsWeight` = 3.1 (boundary) | `hostDeliveryCost` = 5 | `hostDeliveryCost` = 3 |
| `POST /order-and-go/v1/delivery` | `productsWeight` sent as a string | 400 Bad Request | 200 OK, cost 5 |

### Patterns I noticed

- **Missing input type validation.** In the kits, products and delivery endpoints, a number sent as a string is accepted instead of returning `400 Bad Request`.
- **Missing `null` validation** on the delivery parameters.
- **Boundary errors in the cost calculation.** At the limits of items and weight the service returns the wrong price tier.
- **Delivery window not enforced** for requested times outside the allowed hours.

## Conclusion

Most of the functionality works as required and does not stop the application from running. The bugs found can still cause real problems for the business: deliveries ordered outside the allowed hours, wrong delivery prices at the limits of item count and weight, and unvalidated data types. These could lead to customer complaints and refunds, so **I recommended fixing them before release.**

## Deliverables

- Google Sheets workbook with the checklist of 65 API test cases, covering expected and actual results, statuses and bug links
- Jira project with the bug reports (project key `AM3G4S`; the board is private, so the bug IDs are listed in the workbook rather than linked here)
- Test report with conclusions
- Full workbook: [https://docs.google.com/document/d/18AwwAwdURQSIla3qHGV7GDqLLTeu1qMT/edit]

## Tools and techniques

- **Postman**: sending requests and checking responses
- **apiDoc**: API documentation
- **Jira**: bug reporting
- **Google Sheets**: checklist and test case documentation
- **Techniques**: equivalence class partitioning, boundary value analysis, positive and negative testing, REST API testing (status codes and response bodies)

## What I practiced

- Reading API documentation and back-end requirements
- Designing API test cases with equivalence classes and boundary values
- Verifying HTTP status codes and response data
- Reporting API bugs with the request, the expected response and the actual response
- Summarizing test results with a release recommendation

## Author

**André Martins**: QA Engineer bootcamp graduate, TripleTen
