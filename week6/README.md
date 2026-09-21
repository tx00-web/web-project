# Week 6 Project Milestone: React Authentication and Backend Tests

Complete the browser authentication flow and add automated tests for the backend API.

> [!NOTE]  
> The [project-wide requirements](../project-requirements.md) apply throughout this milestone.

## Learning outcomes

By the end of this week, you should be able to:

- build signup and login flows in React;
- change navigation and route access based on authentication state;
- send JWTs with protected API requests;
- test an Express API with Vitest and Supertest;
- test authorization and data ownership.

## Frontend

Apply React JWT authentication, conditional navigation, and conditional routing.

The frontend uses authentication state to control navigation, access to protected pages, and authenticated API requests. Logging out clears the authentication state.

![React authentication lifecycle](../img/w6d1.svg)

### Tasks

- Create signup and login forms.
- Send credentials to the Week 5 authentication endpoints.
- Store the received token and the minimum user information needed by the UI.
- Attach the token as a Bearer token to protected API requests.
- Add logout behavior.
- Show different navigation links based on authentication state.
- Protect pages that require authentication.
- Redirect unauthenticated users away from protected pages.
- Prevent authenticated users from seeing login/signup pages if that fits the project flow.
- Show form errors returned by the backend.

Do not include the JWT secret in the frontend. A token stored in the browser must be sent only when the request requires authentication.

## Backend

Apply backend integration testing with Vitest and Supertest.

### Test setup

Use Vitest and Supertest to exercise the Express application through HTTP requests. Integration tests must use an isolated test database rather than development data.

![Backend integration testing architecture](../img/w6d2.svg)

- Export the Express `app` separately from the file that calls `listen`.
- Use a separate test database.
- Store the test database URI in the test environment configuration.
- Add `test` and, optionally, `test:watch` npm scripts.

### Required test coverage

Use Vitest with Supertest to test:

- signup with valid credentials;
- signup with invalid or duplicate credentials;
- login with valid and invalid credentials;
- getting primary-resource data as JSON;
- creating a valid primary resource;
- rejecting an invalid primary resource;
- updating and deleting an owned resource;
- rejecting a protected request without a token;
- rejecting malformed or invalid tokens;
- confirming that one user cannot read or change another user's private resource.

Each test must use predictable data. Reset test data before or between tests and close the Mongoose connection after the test suite.

## Test expectations

For each important test, verify at least one behavior:

- status code;
- response content or shape;
- Content-Type;
- database state before and after the request;
- authentication behavior.

## Week 6 deliverables

Frontend:

- [ ] signup and login work through the UI;
- [ ] token is attached to protected requests;
- [ ] logout clears authentication state;
- [ ] navbar changes with authentication state;
- [ ] protected routes redirect correctly;
- [ ] authentication errors are visible;
- [ ] authentication forms have labels, keyboard support, and clear errors.
- [ ] all protected CRUD operations work through the authenticated frontend.

Backend:

- [ ] Vitest and Supertest are installed;
- [ ] `npm test` runs independently of `npm start`;
- [ ] tests use a separate database;
- [ ] public and protected route tests pass;
- [ ] invalid input and authentication cases are covered;
- [ ] tests check that one user cannot access another user's private data;
- [ ] tests clean up their database state and connection.

## Checkpoint

Demonstrate the complete signup-to-protected-page flow. Then run the backend test suite from a clean terminal.

## Collaboration and quality

- [ ] Use feature branches and make focused commits.
- [ ] Review a team member's pull request.
- [ ] Check the login and signup flows with a keyboard.
- [ ] Keep `main` runnable and `npm test` passing.
- [ ] Update each student's contribution record.

