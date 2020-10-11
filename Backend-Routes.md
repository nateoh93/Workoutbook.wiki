# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns user information of displayed posts and comments and for the user search feature
+ `GET /api/users/:id` - returns user information
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - updates user information

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns all relevant posts
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edits a post
+ `DELETE /api/posts/:id` - removes a post

### `comments`
+ `POST /api/comments` - creates a comment
+ `PATCH /api/comments/:id` - edits a comment
+ `DELETE /api/comments/:id` - removes a comment

### `likes`
+ `POST /api/likes` - like a post
+ `DELETE /api/likes` - unlike a post

### `friendships`
+ `GET /api/friends` - returns all friends of a user / deletes any friend requests
+ `POST /api/friends` - creates a new friendship

### `friend_requests`
+ `POST /api/requests` - send a friend request
+ `DELETE /api/requests/:id` - delete a friend request