# Week 8 Project Milestone: Finalize the Project

This week is reserved for integrating, testing, polishing, and presenting the full-stack project. 

> [!NOTE]  
> The [project-wide requirements](../project-requirements.md) apply throughout this milestone.

By this stage, the individual technologies and features developed during the previous weeks should form one integrated full-stack application.

![Completed full-stack application](../img/w8d1.svg)

## Learning outcomes

By the end of this week, you should be able to:

- integrate a React frontend with an Express and MongoDB backend;
- test the complete user flow;
- check accessibility, security, and deployment;
- document how another person can run the project;
- explain the completed project and your own contribution.

## 1. Complete the MVP

Review the Week 1 project brief and confirm that the agreed MVP is complete.

The minimum completed flow is:

1. a user signs up;
2. the user logs in;
3. the user views their project data;
4. the user creates a primary resource;
5. the user edits the resource;
6. the user deletes the resource;
7. the user logs out.

If a feature from the original plan is unfinished, the team must either finish it or explain why it is outside the final MVP.

## 2. Final frontend review

Verify:

- the UI uses reusable React components;
- list and conditional rendering are correct;
- state updates are immutable;
- forms have validation;
- API work shows loading, empty, success, and error states;
- authentication changes navigation and route access;
- Custom Hooks remove meaningful duplication;
- layout works at desktop and mobile widths;
- no unused demo pages or placeholder content remain.

## 3. Final backend review

Verify:

- the Express application is organized with routes, controllers, models, and middleware;
- all CRUD routes use MongoDB through Mongoose;
- passwords are hashed and JWT secrets are not exposed;
- protected routes enforce authentication and ownership;
- CORS and environment configuration work correctly;
- invalid input and missing resources receive useful responses;
- Swagger UI matches the real API;
- the frontend and backend are deployed to Render;
- `npm test` passes from a clean setup.

## 4. Documentation and repository handoff

Update the root `README.md` so another developer can run the project. Include:

- project description and features;
- architecture and folder structure;
- prerequisites;
- frontend installation and start commands;
- backend installation and start commands;
- required environment variable names;
- database setup;
- backend test command;
- link or path for Swagger documentation;
- known limitations;
- team members and responsibilities.

Add `.env.example` files where needed and confirm that `.env`, `node_modules`, test coverage output, and other generated files are ignored.

## 5. Final verification

Follow the verification process below to identify and resolve outstanding issues before submitting and presenting your project.

![Final project verification](../img/w8d2.svg)

Perform end-to-end checks in a clean browser session:

- [ ] signup rejects invalid input;
- [ ] signup and login both work;
- [ ] unauthorized pages and API routes are protected;
- [ ] all primary-resource CRUD operations work;
- [ ] users cannot access another user's private data;
- [ ] network and validation errors are understandable;
- [ ] refreshes and navigation do not break the application;
- [ ] the main flow works with keyboard-only navigation;
- [ ] the backend test suite passes from a clean setup;
- [ ] Swagger UI can describe and execute an authenticated request;
- [ ] the deployed frontend communicates with the deployed backend;
- [ ] the frontend, backend, and Swagger URLs are recorded in the project README;
- [ ] the accessibility checks in the project requirements are complete;
- [ ] every team member has updated their contribution record.

## Optional enhancements

Only after all MVP and quality requirements pass, the team may add:

- React Context for shared authentication state;
- `useReducer` for more complex state transitions;
- search, filtering, sorting, or pagination;
- automated accessibility testing;
- screen-reader testing;
- additional resources or relationships.

Optional enhancements must not replace or break any required course feature.

## Final submission checklist

- [ ] project source code;
- [ ] complete root documentation;
- [ ] `.env.example` files without secrets;
- [ ] passing automated backend tests;
- [ ] working Swagger/OpenAPI documentation;
- [ ] completed accessibility checks;
- [ ] working Render deployment with public URLs;
- [ ] contribution record for every team member;
- [ ] final demonstration;
- [ ] brief description of each team member's contribution.

## Final presentation

Prepare a 5–8 minute demonstration:

1. Explain the problem and the target user.
2. Show the complete frontend user flow.
3. Explain one important backend or security decision.
4. Run the automated tests and show Swagger UI.
5. Show the deployed application.
6. Explain one technical challenge and how you solved it.
7. Describe one possible future improvement.

Every team member should be ready to explain their own work.

## Collaboration and quality

- [ ] Keep `main` stable and complete any final reviewed pull requests.
- [ ] Run the full test suite from a clean setup.
- [ ] Check the main deployed flow with a keyboard.
- [ ] Confirm that every team member has a clear contribution record.
- [ ] Keep the final repository free of secrets and generated files.
