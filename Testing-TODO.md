# Testing

## Test Strategy


### Backend

For the backend, our strategy was to have one test per function. The test should cover the success path along with every edge case within reason. The tests will not attempt to cover nested functions. The assumption here is that every function used by the tested function is covered in another test and is working as intended.

There are four main kinds of functions being tested:

- API route handler

These functions expose the API's functionality and handle validation, parsing, authentication, access control, and make calls to database functions. The tests try to cover every possible error and verify that successful requests are reflected in the database. It's important to test authentication and access control errors to ensure security.

- Database CRUD functions.

These functions are responsible for interacting with the database at the lowest level using SQL queries. They perform no additional validation and not expected to return errors. With that in mind, the strategy here is to only test the expected inputs, since unexpected input would be caught by route handlers. The goal is to verify that SQL queries run without errors, and that the database contains the correct changes.

- Import/export functions

TODO madeline

- Utility functions

These functions are utilities created to reduce code bloat and prevent repeated code. They are typically straighforward to test and involve covering a number of cases to verify that the logic is sound.

### Frontend



## Test Results

### Backend

Successful tests: 112/112

| Function Coverage | Line Coverage      | Region Coverage    |
| ----------------- | ------------------ | ------------------ |
| 94.04% (505/537)  | 95.20% (4939/5188) | 87.53% (6179/7059) |

