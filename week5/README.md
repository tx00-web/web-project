# Week 5 Project Milestone: API Integration and Authentication

Connect the React application to the Express API and secure user-owned project data.

> [!NOTE]  
> The [project-wide requirements](../project-requirements.md) apply throughout this milestone.

## Learning outcomes

By the end of this week, you should be able to:

- load and change API data with `fetch` and `useEffect`;
- show loading, empty, success, and error states;
- hash passwords and issue JWTs;
- protect API routes with authentication middleware;
- prevent users from reading or changing another user's private data.

## Frontend

Apply the Fetch API and `useEffect`.

Connect the React frontend to the Express API. HTTP responses are used to update React state and display the appropriate interface.

![Frontend-to-backend data flow](../img/w5d1.svg)

### Tasks

- Replace the local primary-resource sample data with data fetched from the backend.
- Use `useEffect` for the initial data request.
- Display separate loading, success, empty, and error states.
- Refactor create, update, and delete interactions to call the API.
- Send the correct HTTP method, headers, and JSON body.
- Refresh or update local UI state after successful mutations.
- Keep API URLs in one appropriate configuration location.
- Handle failed responses without silently treating them as successful.

At the end of this milestone, the application should consume real backend data. Authentication forms are completed in Week 6.

> [!IMPORTANT]
> Complete the first frontend API connection before you add authentication middleware. You may test the first version of the API without protection during development. After you protect the private routes, test authenticated CRUD operations in Postman with a valid JWT.
>
> In Week 6, you will complete the frontend login flow and send authenticated requests from the browser. Do not leave private routes unprotected only because the frontend is not ready. This would create a security risk.

## Backend

Apply CORS, password hashing, bcrypt, JWT, environment variables, and protected routes.

### User model

Create a Mongoose user model with at least:

- a unique email;
- a hashed password;
- any minimal profile fields needed by the project.

Never store or return a plaintext password.

### Authentication endpoints

Implement:

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/users/signup` | Register a user and return a token |
| `POST` | `/api/users/login` | Verify credentials and return a token |

During signup, the backend hashes and stores the user's password. During login, the backend verifies the supplied credentials. Successful authentication results in a JWT being returned to the client.

![Signup, login and token issuance](../img/w5d2.svg)


Requirements:

- hash passwords with `bcrypt`;
- compare hashes during login;
- issue a JWT after successful signup or login;
- keep the JWT secret in an environment variable;
- return only necessary user information with the token.

### Protected resources

Authentication establishes the identity of the requesting user, while authorization determines whether that user is allowed to access or modify a resource.

![Protected API request](../img/w5d3.svg)


- Add authentication middleware.
- Read the Bearer token from the `Authorization` header.
- Verify the token and attach the authenticated user to the request.
- Protect routes that read or change private user data.
- Store the owner's user ID on every protected resource.
- Only return or change resources that belong to the authenticated user.
- Return an authorization error when one user tries to read, update, or delete another user's private resource.

### Server configuration

- Configure CORS for the frontend origin.
- Keep port, database URI, and JWT secret in environment variables.
- Add or refine centralized error-handling middleware.
- Add `.env.example` without real secrets.

## Week 5 deliverables

Frontend:

- [ ] data loads from the Express API with `useEffect`;
- [ ] loading and error states are visible;
- [ ] create, edit, and delete call the API;
- [ ] failed requests are shown to the user;
- [ ] no hard-coded backend URL is duplicated across components.

Backend:

- [ ] CORS is configured;
- [ ] signup and login use bcrypt;
- [ ] JWT is returned after authentication;
- [ ] protected routes reject missing or invalid tokens;
- [ ] private read routes reject access to another user's data;
- [ ] user ownership is enforced for private resources;
- [ ] `.env.example` includes all required variables;
- [ ] environment configuration, secret handling, and ownership have been checked.

## Checkpoint

Use Postman to sign up, copy the returned token, and perform an authorized request. Confirm that a request without a token is rejected.

## Collaboration and quality

- [ ] Use feature branches and make focused commits.
- [ ] Review a team member's pull request.
- [ ] Check API error messages in the frontend.
- [ ] Keep `main` runnable.
- [ ] Update each student's contribution record.

