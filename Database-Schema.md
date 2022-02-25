# Database Schema

 ## `users`

|  **column name**  | **data type** |       **details**         |
|:-----------------:|:-------------:|:-------------------------:|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

- `has_many` playlists




 ## `artists`
| **column name** | **data type** |        **details**        |
|:---------------:|:-------------:|:-------------------------:|
| `id`            | integer       | not null, primary key     |
| `artist_name`   | string        | not null, indexed, unique |
| `genre`         | string        | not null, indexed         |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

- `has_many` songs
- `has_many` albums



 # `songs`
| **column name** | **data type** |           **details**          |
|:---------------:|:-------------:|:------------------------------:|
| `id`            | integer       | not null, primary key          |
| `song_title`    | string        | not null, indexed              |
| `album_id`      | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

- `belongs_to` artist
- `belongs_to` album

 # `playlists`
|      **column name**     | **data type** |           **details**          |
|:------------------------:|:-------------:|:------------------------------:|
| `id`                     | integer       | not null, primary key          |
| `playlist_name`          | string        | not null, indexed, unique      |
| `user_id`                | integer       | not null, indexed, foreign key |
| `created_at`             | datetime      | not null                       |
| `updated_at`             | datetime      | not null                       |

- `belongs_to` user


 # `albums`
| **column name** | **data type** |           **details**          |
|:---------------:|:-------------:|:------------------------------:|
| `id`            | integer       | not null, primary key          |
| `album_title`   | string        | not null, indexed, unique      |
| `artist_id`     | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

- `has_many` songs
- `belongs_to` artist

 ## `artist songs`
| **column name** | **data type** |           **details**           |
|:---------------:|:-------------:|:-------------------------------:|
| `id`            | integer       | not null, primary key           |
| `artist_id`     | integer       | not null, indexed, foreign key  |
| `song_id`       | integer       | not null, indexed, foreign key  |
| `created_at`    | datetime      | not null                        |
| `updated_at`    | datetime      | not null                        |

 ## `playlist songs`
| **column name** | **data type** |           **details**           |
|:---------------:|:-------------:|:-------------------------------:|
| `id`            | integer       | not null, primary key           |
| `playlist_id`   | integer       | not null, indexed, foreign key  |
| `song_id`       | integer       | not null, indexed, foreign key  |
| `created_at`    | datetime      | not null                        |
| `updated_at`    | datetime      | not null                        |
