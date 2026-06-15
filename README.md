# Conduit API Testing

A personal learning project focused on manual API testing using Postman.

## About the Project

This is a practice project I built while learning API testing. I tested the Conduit API — a blogging platform API — using Postman, covering different endpoints and scenarios.

The goal was to understand how APIs work, how to write and organize requests in Postman, and how to document the bugs I found.

## What's Inside

* **Postman Collection** — all requests organized by feature, including happy path and negative scenarios
* **Bug Report** — 12 bugs found during testing, with steps to reproduce, expected vs actual results, and screenshots
* **Test Cases** — 107 test cases

## Features Tested

* Authentication (Register, Login)
* Create / Edit / Delete Article
* Get Articles (including pagination with limit and offset)
* Get Single Article
* Comments (Add, Get, Delete)
* Article Favorites
* Profile Settings
* Follow

## Project Artifacts and Examples

### Postman Collection

Collection organized by feature, including positive and negative scenarios.

![Postman Collection](Screenshots/postman-collection.png)

### Test Cases

107 manually designed and executed test cases.

![Test Cases](Screenshots/test-cases.png)

### Example Defect

Sample bug report documenting a defect discovered during testing.

![Bug Report](Screenshots/bug-report.png)

## Tools Used

* Postman
* Conduit API

## How to Use the Collection

1. Download the `Conduit_Fresh_postman_collection.json` file
2. Open Postman
3. Click **Import** and select the file
4. Set up an environment variable called `base_url` with the value:

```text
https://conduit-api.bondaracademy.com/api
```

5. Run the requests

## Bugs Found

1. favoritesCount can become negative - High
2. User can favorite the same article multiple times - Medium
3. Invalid slug returns 500 when adding favorite - Medium
4. Invalid slug returns 500 when removing favorite - Medium
5. Profile update accepts invalid email format - Medium
6. Empty request body returns 500 Internal Server Error - Medium
7. Profile update returns 500 when updating with existing email - Medium
8. Negative offset returns 500 Internal Server Error - Medium
9. Adding comment to non-existent article returns 500 - Medium
10. GET comments with invalid slug returns 200 instead of 404 - Low
11. Following an invalid user returns 500 Internal Server Error instead of 404 Not Found - Medium
12. Unfollowing an invalid user returns 500 Internal Server Error instead of 404 Not Found - Medium

For full details, see the Bug Report.

## Notes

This is a learning project. Feedback is welcome!
