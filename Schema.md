# Database Schema

## `users`
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id             ` | integer   | not null, primary key     |
| `email          ` | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token  ` | string    | not null, indexed, unique |
| `fname          ` | string    | not null                  |
| `lname          ` | string    | not null                  |
| `birthday       ` | date      | not null                  |
| `bio            ` | text      |                           |
| `city           ` | string    |                           |
| `work           ` | string    |                           |
| `school         ` | string    |                           |
| `created_at     ` | datetime  | not null                  |
| `updated_at     ` | datetime  | not null                  |

+ index on `email`, `session_token`, `unique: true`
+ `users` will have many `posts`, `comments`, `friends`

## `posts`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id        `  | integer   | not null, primary key          |
| `body      `  | text      | not null                       |
| `profile_user_id`  | integer   | not null, indexed, foreign key |
| `post_author_id `  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `profile_user_id`, `post_author_id`
+ both `profile_user_id` and `post_author_id` reference `users`
+ `posts` will have many `comments`
+ `posts` will belong to `users`

## `comments`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id        `  | integer   | not null, primary key          |
| `body      `  | text      | not null                       |
| `post_id`  | integer   | not null, indexed, foreign key |
| `comment_author_id `  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `post_id`, `comment_author_id`
+ `comment_author_id` references `users`
+ `post_id` references `posts`
+ `comments` will belong to `posts`
+ `comments` will belong to `users`
+ `comments` will be `dependent: destroy` on `posts`

## `friendships`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id        `  | integer   | not null, primary key          |
| `user1_id  `  | integer   | not null, indexed, foreign key |
| `user2_id  `  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `[user1_id, user2_id]`, `unique: true`
+ both `user1_id` and `user2_id` reference `users`
