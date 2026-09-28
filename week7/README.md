# Week 7 Project Milestone: Custom Hooks and API Documentation

Refactor reusable frontend logic into Custom Hooks and publish an accurate API contract.

> [!NOTE]  
> The [project-wide requirements](../project-requirements.md) apply throughout this milestone.

## Learning outcomes

By the end of this week, you should be able to:

- find reusable state and request logic in React components;
- create and use Custom Hooks correctly;
- describe an API contract with OpenAPI;
- serve and test Swagger UI;
- prepare the application for Render deployment.

## Frontend

Apply Custom Hooks and reusable React logic.

Custom Hooks allow components to reuse stateful logic without duplicating implementation details. Components remain responsible for rendering their interfaces.

![Custom Hook refactoring](../img/w7d1.svg)

### Required refactoring

Identify repeated logic in at least two components. Move suitable logic into named Custom Hooks stored in `src/hooks`.

Choose hooks that fit the project. Common options include:

- `useFetch` for GET requests, loading state, and errors;
- `useAuth` for shared login/signup request logic;
- `useField` for controlled form fields;
- a project-specific hook for creating, updating, or deleting resources.

### Custom Hook requirements

- Every custom hook name must start with `use`.
- Hooks must follow the Rules of Hooks.
- Components should receive clear values and functions from the hook.
- A hook should contain reusable behavior, not a single line copied from one component.
- Do not move all application code into one hook.
- Keep visible UI in the components and reusable state/request logic in the hooks.

Refactor at least two existing components to use the new hook or hooks. Confirm that authentication and CRUD features still work after the refactor.

## Backend

Apply REST API documentation with OpenAPI and Swagger.

The OpenAPI specification describes the API contract, while Swagger UI provides an interactive interface for exploring and testing the implemented endpoints.

![OpenAPI and Swagger architecture](../img/w7d2.svg)

### Documentation

Create an OpenAPI document for every implemented endpoint. Include:

- path and HTTP method;
- short summary and description;
- request parameters or body;
- request and response examples;
- success status codes;
- validation, authentication, and not-found responses;
- primary-resource and user schemas;
- Bearer JWT authentication for protected routes.

Serve interactive documentation from the Express application, normally at:

```text
/api-docs
```

Use `swagger-ui-express` and a static OpenAPI file or `swagger-jsdoc`.

### Verify the documentation

Check the generated specification against the actual application:

- route prefixes must be correct;
- public endpoints must not incorrectly require JWT;
- protected endpoints must show Bearer authentication;
- request fields and examples must match the Mongoose models and controllers;
- every documented status code must match actual API behavior.

## Deployment preparation

Prepare the project for deployment in Week 8:

- confirm that the frontend production build completes;
- confirm that the backend starts with environment variables;
- list all required Render environment variables;
- check the production frontend URL and backend URL;
- prepare the backend Render service;
- connect the backend to the production MongoDB database;
- decide the production CORS origin.

Do not add real secret values to Git or to the project README.

## Week 7 deliverables

Frontend:

- [ ] at least two reusable Custom Hooks;
- [ ] hooks are stored in a hooks folder;
- [ ] at least two components were refactored;
- [ ] no duplicated fetch/auth/form logic remains in those components;
- [ ] loading and error behavior still works.

Backend:

- [ ] OpenAPI/Swagger document is valid;
- [ ] all API endpoints are documented;
- [ ] Swagger UI is served by Express;
- [ ] schemas and examples match the implementation;
- [ ] Bearer authentication is documented and usable in Swagger UI;
- [ ] the production build and deployment configuration have been checked.

## Checkpoint

Open Swagger UI, authorize with a JWT, and execute a protected endpoint. In a team code review, identify where a duplicated frontend workflow was extracted into a Custom Hook.

## Collaboration and quality

- [ ] Use feature branches and make focused commits.
- [ ] Review a team member's pull request.
- [ ] Check that the refactor did not reduce accessibility.
- [ ] Keep `main` runnable and all tests passing.
- [ ] Update each student's contribution record.

