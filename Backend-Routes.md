## HTML
* `GET /StaticPagesController#root`
## API Endpoints

### users
* `POST /api/users` - Sign Up 
* `PATCH /api/users/:id` - edit a user
### session
* `POST /api/session` - Log In
* `DELETE /api/session` - Log Out
### lists
* `GET /api/users/:user_id/lists` - return all a users lists
* `GET /api/users/:user_id/lists/:id` - return a user list
* `POST /api/users/:user_id/lists/:id` - create a list
* `PATCH /api/users/:user_id/lists/:id/edit` - edits a list
* `DELETE /api/users/:user_id/lists/:id` - removes a list

### tasks
* `GET /api/users/:user_id/lists/tasks` - return all tasks of a user
* `GET /api/lists/list_id/tasks` - return all tasks of a list
* `GET /api/lists/list_id/tasks/:id` - return a task
* `POST /api/lists/list_id/tasks/:id` - create a task
* `PATCH /api/lists/list_id/tasks/:id` - edit a task
* `DELETE /api/lists/list_id/tasks/:id` - remove a task


