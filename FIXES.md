# FIXES

## Bug 1: Missing comma in ServiceRequest schema

- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the priority property, causing a JavaScript syntax error.
- Fix: Added the missing comma between the priority and status properties.

## Bug 2: Students get administrator access

- File: src/middleware/auth.js
- Why it happened: `requireAdmin` used `=` instead of `===`, so it set every user's role to admin and always allowed them.
- Fix: Changed the assignment to the comparison `===`.

## Bug 3: Request statuses can be skipped

- File: src/utils/workflow.js
- Why it happened: `canTransition` accepted any later status (`next > current`).
- Fix: Only the next step is allowed (`next === current + 1`).

## Bug 4: Any student can read any request

- File: src/routes/requests.js
- Why it happened: `GET /:id` did not check ownership, unlike PUT and DELETE.
- Fix: Added the `isOwnerOrAdmin` check, which returns 403 to other students.

## Bug 5: Wrong unresolved statistics

- File: src/routes/requests.js
- Why it happened: The filter excluded only `Resolved`, so `Closed` requests were counted as unresolved.
- Fix: Match only the open statuses: `Submitted`, `Assigned` and `In Progress`.

## Bug 6: Password hash returned by the API

- File: src/models/User.js
- Why it happened: The whole user document, including `password`, was sent by register, login and me.
- Fix: Added a `toJSON` transform that removes `password`.

## Bug 7: Error responses leak details and use wrong status codes

- File: src/middleware/errorHandler.js
- Why it happened: Every error response included the stack trace, and invalid ids or input caused 500 errors.
- Fix: Removed the stack, mapped invalid input to 400 and duplicate email to 409, and hid internal messages for 500.

## Warning: Duplicate schema index on email

- File: src/models/User.js
- Why it happened: The index was declared twice, by `unique: true` and by `userSchema.index()`.
- Fix: Removed the extra `userSchema.index()` call.
