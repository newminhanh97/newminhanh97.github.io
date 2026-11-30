---
sort: 2
navTitle: API Testing Knowledge
---

# API Testing Knowledge

## 1. What is an API?

An API is an interface that allows applications to communicate. In REST API
testing, I verify requests and responses, including methods, paths, parameters,
headers, authentication, body, status codes, and errors.

## 2. What tools do you use for API testing?

I commonly use Postman or Swagger for manual API testing and automation tools
such as REST Assured or JavaScript-based HTTP libraries. I select tools based
on the team stack and CI/CD integration.

## 3. What HTTP methods do you test?

I test GET for retrieval, POST for creation or actions, PUT or PATCH for
updates, and DELETE for removal. I verify the intended operation and data
changes.

## 4. What status codes should you know?

Important codes include 200 OK, 201 Created, 400 Bad Request, 401
Unauthorised, 403 Forbidden, 404 Not Found, 409 Conflict, and 500 Server Error.

## 5. What is the difference between 401 and 403?

401 means authentication is missing or invalid. 403 means authentication may
succeed, but the authenticated user is not authorised to perform the action.

## 6. How do you test authentication and authorisation?

I verify valid and invalid credentials, expired or revoked tokens, missing
tokens, role permissions, resource ownership, and access across user roles.

## 7. What should be validated in a response?

I validate status code, response body, headers, data types, mandatory fields,
values, relationships, timestamps, pagination, and error structure.

## 8. How do you test negative API scenarios?

I test missing or invalid parameters, wrong data types, boundary values,
invalid JSON, duplicate records, unauthorised actions, unsupported methods,
and server or dependency failures.

## 9. What is API contract testing?

Contract testing verifies that a provider and consumer agree on the API
format and behaviour. It prevents integrations breaking when fields, types,
headers, or responses change.

## 10. How do you test API data integrity?

I compare API results with database state and downstream systems. I verify
create, update, delete operations, constraints, relationships, idempotency,
and no unintended data changes.
