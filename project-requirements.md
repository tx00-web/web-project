# Full-Stack Project Requirements

Use these requirements throughout the project in addition to each week's milestone.

## Explicit learning outcomes

By the end of the project, you should be able to:

- design a small full-stack application from user needs and user stories;
- build a React interface with reusable components, props, lists, state, events, forms, routing, and Custom Hooks;
- create a REST API with Node.js and Express;
- implement CRUD operations with MongoDB and Mongoose;
- organize a backend with routes, controllers, models, and middleware;
- connect a React application to an API with `fetch` and `useEffect`;
- hash passwords and implement JWT-based authentication;
- protect routes and enforce ownership of user data;
- handle validation, loading, empty, success, and error states;
- test an Express API with Vitest and Supertest;
- document an API with OpenAPI and Swagger;
- use Git to collaborate and explain your individual contribution;
- apply accessibility principles to the interface;
- deploy the frontend and backend to Render;
- explain technical decisions and demonstrate the completed application.

## Estimated workload

Plan for **5 credits × 27 hours = 135 hours per student** for the complete project. A simple plan is **17 hours per week in Weeks 1–7 and 16 hours in Week 8**.

This estimate includes:

- course review and implementation;
- independent research;
- development and debugging;
- code review and testing;
- documentation and deployment;
- presentation preparation.

Include planning, team meetings, pair programming, and review time in these hours. Adjust the plan when a task is more difficult, but do not leave integration and testing until the final week.

## Git workflow requirements

Every team must:

- host the project in a shared Git repository;
- use `main` as the stable branch;
- create a short-lived feature branch for each task;
- use meaningful branch names, for example:
  - `feature/create-resource-form`
  - `feature/auth-middleware`
  - `fix/update-validation`;
- make small, focused commits with messages that describe the change;
- keep `.env`, `node_modules`, build output, and coverage output out of version control;
- create a pull request before merging a feature into `main`;
- review and approve team members' pull requests before merging;
- resolve conflicts through the feature branch instead of force-pushing or rewriting shared history;
- remove completed feature branches after merging;
- keep `main` runnable at every checkpoint.

### Recommended workflow

1. Update your local `main` branch.
2. Create a feature branch.
3. Implement and test one focused task.
4. Commit the tested changes.
5. Push the branch and open a pull request.
6. Ask a team member to review it.
7. Address the review comments.
8. Merge the pull request.
9. Update the local `main` branch before starting the next task.

Do not submit one final commit containing the entire project. Each student must have a traceable history of meaningful commits.

## Individual contribution tracking

Each team member must maintain evidence of their work. Git history is part of this evidence.

### Shared task board

Track work in GitHub Issues, a project board, or an agreed equivalent. Every task should have:

- a clear title;
- a description and acceptance criteria;
- one responsible student;
- a status;
- a link to the resulting pull request or commit.

### Weekly contribution record

Add a short entry to `CONTRIBUTIONS.md` every week:

```text
Week:
Student:
Tasks completed:
Relevant commits or pull requests:
Tests performed:
```

### Final contribution summary

The repository must identify:

- what each student implemented;
- which frontend, backend, testing, and deployment tasks each student owned;
- which pull requests each student authored and reviewed;
- any pair-programming work.

Every student must contribute meaningful frontend, backend, collaboration, or integration work and be able to explain it.

## Accessibility requirements

The finished application must be usable with a keyboard and understandable without relying only on color, layout, or images.

Complete these checks:

- use semantic HTML elements for headings, navigation, buttons, forms, and main content;
- keep heading levels in a logical order;
- provide a visible, descriptive label for every form control;
- give meaningful images informative `alt` text and decorative images empty `alt` text;
- make all interactive controls usable with the keyboard;
- provide a visible focus indicator;
- use descriptive link and button text;
- associate validation messages with the relevant input;
- clearly present or announce important loading, success, and error messages;
- do not communicate status only with red, green, or another color;
- provide sufficient color contrast;
- make the interface usable when zoomed and at mobile widths;
- ensure dialogs and menus do not trap or lose keyboard focus;
- test the main flow with keyboard navigation and a browser accessibility check.

Avoid disabling zoom and avoid replacing standard HTML controls with custom elements unless equivalent keyboard and accessibility behavior is implemented.

## Deployment

Deploy the application to Render and provide working public URLs.

- create a Render Web Service for the Express backend;
- use the build and start commands from the backend project;
- add Atlas database, JWT, and other secrets as Render environment variables;
- ensure public, protected, and documented API routes work in the deployed service;
- verify MongoDB connectivity;
- configure CORS to allow the deployed frontend origin;
- confirm Swagger UI is available from the deployed API.
- connect the API to the MongoDB database that the team will use in production.
- verify signup, login, CRUD, and logout against the deployed backend.

### Deployment evidence

Include in the project `README.md`:

- the deployed URL;
- the deployed Swagger UI URL;
- a short description of the required environment variables;
- the production CORS setup;
- the build and start commands.

Never put a real secret in the README, source code, screenshots, or Git history.

## Example completed project

Review this demonstration for an example of the expected type of working full-stack project:

- [Example completed web project](https://youtu.be/fZK57PxKC-0)

Treat the video as an example, not as a template to copy. Choose and design your own project while meeting the technical requirements.
