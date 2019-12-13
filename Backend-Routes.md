## HTML
* `GET /StaticPagesController#root`
## API Endpoints

### users
* `GET /api/users` - returns users
* `POST /api/users` - Sign Up 
### session
* `POST /api/session` - Log In
* `DELETE /api/session` - Log Out
### lists
* `GET /api/users/:user_id/lists` - returns all a users lists
* `GET /api/users/:user_id/lists/:id` - returns a user list
* `POST /api/users/:user_id/lists/:id` - creates a list
* `PATCH /api/users/:user_id/lists/:id/edit` - edits a list
* `DELETE /api/users/:user_id/lists/:id` - removes a list

### tasks


