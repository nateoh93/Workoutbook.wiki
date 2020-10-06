# Database Schema

## `Users`
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id             ` | integer   | not null, primary key     |
| `email          ` | string    | not null, indexed, unique |
| `password_digest` | string    | not null, indexed, unique |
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

## `Posts`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id        `  | integer   | not null, primary key          |
| `body      `  | text      | not null                       |
| `profile_id`  | integer   | not null, indexed, foreign key |
| `author_id `  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `Comments`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id        `  | integer   | not null, primary key          |
| `body      `  | text      | not null                       |
| `post_id`  | integer   | not null, indexed, foreign key |
| `author_id `  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `Friendships`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id        `  | integer   | not null, primary key          |
| `user1_id  `  | integer   | not null, indexed, foreign key |
| `user2_id  `  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |