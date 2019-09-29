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

## `friendships`
| column name | data type | details |
| --- | :---: | --- |
| `id` | integer | not null, primary key |
| `requester_id` | integer | not null, indexed |
| `requested_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `requester_id`
    + `user` who created friend request
* index on `requested_id`
    + `user` who received friend request
* index on `[requester_id, requested_id], unique: true`

## `posts`
| column name | data type | details |
| --- | :---: | --- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed |
| `timeline_owner_id` | integer | not null, indexed |
| `body` | string |  |
| `created_at` | datetime| not null |
| `updated_at` | datetime | not null |
* index on `author_id`
    + `user` who created post
* index on `timeline_owner_id`
    + `user` who owns the timeline the `post` was posted on