# Week 2 Project Milestone: React Foundations and Express CRUD

Build the first version of the project frontend and backend. The goal is to turn the project definition from Week 1 into a basic React interface and a REST API with in-memory data.

> [!NOTE]  
> The [project-wide requirements](../project-requirements.md) apply throughout this milestone.

## Learning outcomes

By the end of this week, you should be able to:

- build a React application with Vite;
- create reusable components with JSX;
- pass data through props;
- build a basic Express server;
- implement and test REST CRUD routes with Postman.

## Frontend

Apply the React introduction, JSX, components, props, and Vite topics.

Organize your React interface into reusable components and pass resource data from parent components to child components through props.

![React component hierarchy](../img/w2d1.svg)

### Tasks

- Create the frontend with Vite.
- Split the interface into reusable components.
- Use JSX correctly, including JavaScript expressions in JSX.
- Pass data from parent components to child components with props.
- Create at least:
  - an `App` component;
  - a navigation or header component;
  - a primary-resource list component;
  - a primary-resource item/card component.
- Use local sample data that matches the resource defined in Week 1.
- Display the list on the page.
- Add a simple form layout, even if it does not submit yet.

Do not use React Router or advanced state-management techniques yet unless they are needed for the current lesson.

## Backend

Apply the Express server, HTTP, JSON, REST, CRUD, and Postman topics.

At this stage, test the Express CRUD API independently using Postman. The backend stores resources in memory without a database connection.

![Express CRUD with in-memory storage](../img/w2d2.svg)

### API

Create an Express server that stores project data in an in-memory JavaScript array.

Implement these primary-resource endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/<resource>` | Read all resources |
| `GET` | `/api/<resource>/:id` | Read one resource |
| `POST` | `/api/<resource>` | Create a resource |
| `PUT` or `PATCH` | `/api/<resource>/:id` | Update a resource |
| `DELETE` | `/api/<resource>/:id` | Delete a resource |

### Backend requirements

- Parse JSON request bodies.
- Return JSON responses.
- Use appropriate status codes for success and common errors.
- Return a clear error when a resource is not found.
- Keep route handlers understandable and separate them into named functions.
- Test every endpoint with Postman.

## Integration status

The frontend may continue to use local sample data this week. The priority is to make the React interface and Express API work independently.

## Week 2 deliverables

Frontend:

- [ ] Vite React application starts successfully;
- [ ] at least four meaningful components;
- [ ] sample resources displayed with props;
- [ ] basic page styling and layout;
- [ ] no runtime errors.

Backend:

- [ ] Express server starts with an npm script;
- [ ] all five CRUD endpoints work;
- [ ] Postman tests cover success and not-found cases;
- [ ] `package.json` includes scripts and required dependencies.

## Checkpoint

Demonstrate to your team one React component receiving and rendering props, and one complete CRUD cycle through Postman.

## Collaboration and quality

- [ ] Use feature branches and make focused commits.
- [ ] Complete at least one reviewed pull request.
- [ ] Check the main frontend flow with a keyboard.
- [ ] Keep `main` runnable.
- [ ] Update each student's contribution record.

