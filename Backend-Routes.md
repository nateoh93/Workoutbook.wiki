# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns user information of displayed posts and comments and for the user search feature
+ `POST /api/users/:id` - returns user information
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - updates user information

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/users/:user_id/posts` - returns all posts of a user
+ `GET /api/users/:user_id/posts/:id` - returns a post of a user
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edits a post
+ `DELETE /api/posts/:id` - removes a post

### `comments`
+ `GET /api/posts/:post_id/comments` - returns all comments of a post
+ `GET /api/posts/:post_id/comments/:id` - returns a comment of a post
+ `POST /api/comments` - creates a comment
+ `PATCH /api/comments/:id` - edits a comment
+ `DELETE /api/comments/:id` - removes a comment

### `likes`
+ `POST /api/posts/:post_id/likes` - like a post
+ `DELETE /api/posts/:post_id/likes` - unlike a post
+ `POST /api/comments/:comments_id/likes` - like a comment
+ `DELETE /api/comments/:comments_id/likes` - unlike a comment

### `friendships`
+ `GET /api/users/:user_id/friends/:id` - returns all friends of a user
+ `POST /api/users/:user_id/friends` - creates a new friendship

### `friend_requests`
+ `POST /api/requests` - send a friend request
+ `DELETE /api/requests/:id` - delete a friend request