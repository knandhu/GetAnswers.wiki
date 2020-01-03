# Backend Routes

## HTML

*  `GET /` `StaticPagesController#root`

## API Endpoints
### `users`

*  `GET /api/users` - returns the list of available users
*  `POST /api/users` - sign up

### `session`

*  `POST /api/session` - log in
*  `DELETE /api/session` - log out

### `questions`

*  `GET /api/questions` - returns all questions
*  `GET /api/questions/:id` - returns question
*  `POST /api/questions` - creates a question
*  `PATCH /api/questions/:id` - edit a question

### `answers`

*  `POST /api/questions/:question_id/answers` - answers a question
*  `PATCH /api/questions/:question_id/answers/:id` - edit an answer

### `votes`

*  `POST /api/questions/:question_id/votes` - vote a question
*  `POST /api/questions/:question_id/answers/:id` - vote an answer



