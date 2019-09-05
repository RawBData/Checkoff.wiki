# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `list`
+ `GET /api/list` - returns lists
+ `GET /api/list/:id` - returns list
+ `POST /api/list` - creates a list
+ `PATCH /api/list/:id` - edit a list
+ `DELETE /api/list/:id` - remove a list

### `tasks`
+ `GET /api/list/:id/tasks` - returns tasks
+ `GET /api/list/:id/tasks/:id` - returns task
+ `POST /api/tasks` - creates a task
+ `PATCH /api/list/:id/tasks/:id` - edit a task
+ `DELETE /api/list/:id/tasks/:id` - remove a task

### `tag`
+ `GET /api/tag` - returns tag
+ `GET /api/tag/:id` - returns task
+ `POST /api/tag` - creates a task
+ `PATCH /api/tag/:id` - edit a task
+ `DELETE /api/tag/:id` - remove a task