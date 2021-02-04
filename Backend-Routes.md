## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `friends`
+ `GET /api/friends` - returns relevant friends (filtered by `data`/`params`)
+ `GET /api/friends/:id` - returns friend
+ `POST /api/friends` - adds a friend
+ `DELETE /api/friends/:id` - removes a friend

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edits a post
+ `DELETE /api/posts/:id` - removes a post

### `comments`
+ `POST /api/comments` - comments on a post
+ `PATCH /api/comments/:id` - edits a comment
+ `DELETE /api/comments/:id` - removes a comment
