# Database Schema

**`user`**

|   `column name`   | `data type` |              `details`             |
|:-----------------:|:-----------:|:----------------------------------:|
| `id`              | integer     | primary key, not null              |
| `email`           | string      | not null, indexed, present, unique |
| `password_digest` | string      | not null, present                  |
| `session_token`   | string      | not null, indexed, unique          |
| `created_at`      | datetime    | not null                           |
| `updated_at`      | datetime    | not null                           |


**`artist`**


**`song`**


**`album`**


**`user`**



