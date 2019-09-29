# Database Schema
## `users`
| column name | data type | details |
| --- | :---: | --- |
| `id` | integer | not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `birth_date` | datetime | not null |
| `gender` | string | not null |
| `bio` | string |  |
| `location` | string |  |
| `current_city` | string |  |
| `hometown` | string |  |
| `workplace` | string |  |
| `education` | string |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email`, `unique: true`
* index on `session_token`, `unique: true`
## `posts`
| column name | data type | details |
| --- | :---: | --- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed |
| `user_id` | integer | not null, indexed |
| `body` | string |  |
| `created_at` | datetime| not null |
| `updated_at` | datetime | not null |