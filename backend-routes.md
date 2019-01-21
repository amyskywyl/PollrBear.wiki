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

### `polls`
+ `GET /api/polls` - returns relevant polls (filtered by `data`/`params`)
+ `GET /api/polls/:id` - returns poll
+ `POST /api/polls` - creates a poll
+ `PATCH /api/polls/:id` - edit a poll
+ `DELETE /api/polls/:id` - remove a poll

### `answers`
+ `POST /api/polls/:poll_id/answers` - create an answer
+ `PATCH /api/polls/:poll_id/answers/:id` - update an answer
+ `DELETE /api/polls/:poll_id/answers/:id` - remove an answer
