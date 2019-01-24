# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the logged in user account information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `groups`
+ `GET /api/groups` - returns relevant groups (filtered by `data`/`params`)
+ `GET /api/groups/:id` - returns group
+ `POST /api/groups` - creates a group
+ `PATCH /api/groups/:id/edit` - edit a group
+ `DELETE /api/groups/:id` - remove a group

### `questions`
+ `GET /api/questions` - returns relevant questions (filtered by `data`/`params`)
+ `GET /api/questions/:id` - returns question
+ `POST /api/questions` - creates a question
+ `PATCH /api/questions/:id/edit` - edit a question
+ `DELETE /api/questions/:id` - remove a question

### `answers`
+ `POST /api/polls/:poll_id/answers` - create an answer
+ `PATCH /api/polls/:poll_id/answers/:id` - update an answer
+ `DELETE /api/polls/:poll_id/answers/:id` - remove an answer
