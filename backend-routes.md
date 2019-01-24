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
+ `GET /api/:group_id/questions` - returns relevant questions (filtered by `data`/`params`)
+ `GET /api/:group_id/:id` - returns question
+ `POST /api/:group_id/questions` - creates a question
+ `PATCH /api/:group_id/:id/edit` - edit a question
+ `DELETE /api/:group_id/:id` - remove a question

### `choices`
+ `POST /api/choices` - create a choice
+ `PATCH /api/choices/:id/edit` - update a choice
+ `DELETE /api/choices/:id` - remove a choice

### `answers`
+ `POST /api/answers` - create an answer
+ `PATCH /api/answers/:id/edit` - update an answer
+ `DELETE /api/answers/:id` - remove an answer
