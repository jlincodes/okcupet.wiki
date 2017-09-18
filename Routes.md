## API Endpoints

### `users`
* `GET /api/users/` - returns users
* `POST /api/users/` - user sign up

### `session` 
* `POST /api/session` - new session
* `DELETE /api/session` - log out

### `questions`
* `GET /api/questions` - returns all questions
* `POST /api/question/:id` - returns one question by id

### `messages`
* `GET /api/messages` - shows messages inbox
* `GET /api/messages/:id`
* `POST /api/messages` - create new message
* `conversation`
    * `GET /api/messages/conversation/:id`
    * `POST /api/messages/conversation` 


***

## Frontend Routes

* `/login`
* `/signup`
* `/users/:userId` - user profile
* `/matches` - browse matches
* `/question` - questions
* `/messages` - message inbox
* `/message` - message conversation
