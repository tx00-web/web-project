# Week 4 Project Milestone: React State and MongoDB Persistence

Make the frontend interactive and replace the backend's in-memory data with persistent MongoDB data.

> [!NOTE]  
> The [project-wide requirements](../project-requirements.md) apply throughout this milestone.

## Learning outcomes

By the end of this week, you should be able to:

- use React state and event handlers;
- build controlled forms and validate user input;
- update arrays and objects without changing the original state;
- add basic client-side routes;
- store and manage data with MongoDB and Mongoose.

## Frontend

Apply event handlers, `useState`, controlled inputs, and basic React routing.

React updates the interface when application state changes. User actions trigger event handlers, which update state and cause React to render the interface again.

![React state and event cycle](../img/w4d1.svg)

### Tasks

- Add state for the interface with `useState`.
- Use event handlers for buttons and form controls.
- Build a controlled create/edit form for the primary resource.
- Validate required fields before submission.
- Add user feedback such as:
  - a success message;
  - a validation message;
  - a disabled submit button;
  - an empty-state message.
- Keep list and form state in an appropriate parent component.
- Use immutable state updates when adding, editing, or removing a resource.
- After React Router is introduced in the lesson, add at least these routes:
  - home;
  - resource list;
  - resource details;
  - not found.

The form may still update local state during this milestone. Connection to the API is completed in Week 5.

## Backend

Apply MongoDB, Mongoose, schemas, models, and persistent CRUD.

Replace the in-memory data storage from previous weeks with persistent MongoDB storage through Mongoose while maintaining the existing REST API contract.

![From in-memory to persistent data](../img/w4d2.svg)

### Tasks

- Connect the Express application to MongoDB.
- Define a Mongoose schema for the primary resource.
- Add suitable field requirements, types, and simple validation.
- Replace the in-memory model with Mongoose operations.
- Keep the same CRUD routes from previous weeks.
- Implement create, find all, find by ID, update, and delete through the model.
- Handle common errors:
  - validation errors;
  - malformed IDs;
  - missing documents.

### Environment configuration

Use an environment variable for the MongoDB connection string. Add `.env.example` to the repository, but never commit the real `.env` file.

## Week 4 deliverables

Frontend:

- [ ] controlled form with meaningful event handlers;
- [ ] local add, edit, and delete interactions;
- [ ] state updates do not mutate arrays or objects directly;
- [ ] clear validation and success feedback;
- [ ] basic navigation works without page refreshes;
- [ ] form controls have labels, linked validation messages, and keyboard support.

Backend:

- [ ] MongoDB connection is successful;
- [ ] primary resource is stored as a Mongoose model;
- [ ] persistent CRUD works after restarting the server;
- [ ] schema validation is demonstrated;
- [ ] malformed-ID and not-found responses are tested.

## Checkpoint

Demonstrate that an item remains in the API after the server is restarted. Demonstrate that a React form changes the UI without directly modifying the current state.

## Collaboration and quality

- [ ] Use feature branches and make focused commits.
- [ ] Review a team member's pull request.
- [ ] Test the form and navigation with a keyboard.
- [ ] Keep `main` runnable.
- [ ] Update each student's contribution record.

