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

## `friendships`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id        `  | integer   | not null, primary key          |
| `user1_id  `  | integer   | not null, indexed, foreign key |
| `user2_id  `  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `user1_id`, `user2_id`
+ both `user1_id` and `user2_id` reference `users`

## `friend_requests`
| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `requester_id` | integer   | not null, indexed, foreign key |
| `requestee_id` | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

+ index on `[requester_id, requestee_id]`, `unique: true`
+ both `requester_id` and `requestee_id` reference `users`

## `likes`
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `author_id`     | integer   | not null, indexed, foreign key |
| `likeable_type` | string    | not null                       |
| `likeable_id`   | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

+ index on `author_id`, `likeable_id`
+ both `likeable_type` and `likeable_id` reference `posts` or `comments`