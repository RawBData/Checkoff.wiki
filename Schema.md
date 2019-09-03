# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |  
| `Facebook`        | string    |                           |  
| `Gmail`           | string    |                           |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `Tasks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null, indexed              |
| `notes`              | text      |                                |
| `start_date`         | date      | not null, indexed              |
| `due_date`           | date      | not null, indexed              |
| `author_id`          | integer   | not null, primary key          |
| `performer_id`       | integer   |                                |
| `list_id`            | integer   | not null, indexed, foreign key |
| `parent_id`          | integer   |                                |
| `complete`           | boolean   |not null, default: false        |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `id` references `tasks`
+ index on `author_id`
+ index on `title`

## `Tags`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `id` references `tags`
+ index on `task_id`
+ index on `title`

## `Taggings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `task_id`            | string    | not null, indexed              |
| `tag_id`             | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `id` references `tagging`
+ index on `task_id`
+ index on `tag_id`