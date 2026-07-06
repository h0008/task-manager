# Task Manager API Design

## Models

User
- id: Long
- name: String (required)
- role: String (required)

Task
- id: Long
- title: String (required)
- priority: String (low|medium|high)
- status: String (pending|done)
- user: User (nullable)

## Endpoints

All request/response bodies use JSON. Paths use plural nouns.

### Users
- GET /users
- POST /users
- PUT /users/{id}/role
- DELETE /users/{id}

### Tasks
- GET /tasks
- POST /tasks
- PUT /tasks/{id}/status
- DELETE /tasks/{id}
- GET /tasks/priority/{priority}
- GET /tasks/priority/{priority}/user/{userId}
- GET /tasks/user/{userId}
- POST /tasks/{taskId}/assign/{userId}

Validation: 400 for invalid input. 404 for missing resources.
