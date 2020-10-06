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