# Week 3 Project Milestone: Lists, Styling, Middleware, and MVC

Improve the structure and presentation of the frontend, then refactor the backend into a maintainable Express application.

> [!NOTE]  
> The [project-wide requirements](../project-requirements.md) apply throughout this milestone.

## Learning outcomes

By the end of this week, you should be able to:

- render lists and empty states in React;
- use stable keys and conditional rendering;
- create a responsive component layout;
- organize an Express application with routers, middleware, and MVC;
- separate request handling from data operations.

## Frontend

Apply lists, component styling, conditional rendering, and the spread operator.

Use conditional rendering to display either a resource list or an empty state. Assign a stable key to each resource rendered with map().

![React list rendering](../img/w3d1.svg)

### Tasks

- Render the primary-resource collection with `map`.
- Give each rendered item a stable React `key`.
- Display a useful empty state when there are no resources.
- Use conditional rendering for states or properties such as:
  - completed/not completed;
  - available/unavailable;
  - an empty optional field;
  - different labels or badges.
- Pass resource properties to components using props, including the spread operator where appropriate.
- Improve the application's visual hierarchy with CSS.
- Make the main layout usable on a small screen.
- Reuse shared components instead of copying large JSX blocks.

## Backend

Apply Express routers, middleware, and MVC.

### Refactor the API

The following diagram illustrates how an incoming HTTP request moves through middleware, a router, a controller, and the data layer. Errors are handled separately by error-handling middleware.

![Express request processing and MVC](../img/w3d2.svg)

Organize the backend so responsibilities are separated:

```text
backend/
  app.js
  routes/
  controllers/
  models/
  middleware/
```

Move the in-memory array and resource operations into a model or data module. Put request handling in controllers and endpoint declarations in an Express router.

### Middleware

Add:

- JSON body parsing;
- a request-logging middleware;
- a not-found middleware;
- an error-handling middleware;
- any small resource-specific middleware the project needs.

Keep the route controller focused on the route's behavior rather than unrelated logging or error handling.

## Data contract

Document the shape of one primary resource. For example:

```json
{
  "id": "example-id",
  "title": "Example title",
  "description": "Example description",
  "status": "active"
}
```

The fields should be chosen for the selected project and remain consistent between frontend sample data and backend responses.

## Week 3 deliverables

Frontend:

- [ ] resources are rendered with `map` and stable keys;
- [ ] at least one meaningful conditional UI state;
- [ ] reusable styled components;
- [ ] responsive list/card layout;
- [ ] empty-state UI.
- [ ] component layouts remain usable on small screens.

Backend:

- [ ] Express router is mounted by `app.js`;
- [ ] controllers handle CRUD operations;
- [ ] data logic is separated from controllers;
- [ ] custom middleware works;
- [ ] Postman tests still pass after the refactor;


## Checkpoint

Ask another team member to follow a request from router to controller to model. They should be able to trace it without finding duplicated CRUD logic in several files.

## Collaboration and quality

- [ ] Use feature branches and make focused commits.
- [ ] Review a team member's pull request.
- [ ] Check keyboard navigation and visible focus styles.
- [ ] Keep `main` runnable.
- [ ] Update each student's contribution record.

