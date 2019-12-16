## `Users`

| column name        |   data type   | details
|:-------------------|:-------------:|:---------------------------|
| `id`               | integer       | not null, primary key      |
| `username`         | string        | not null, indexed, unique  |
| `email`            | string        | not null, indexed, unique  |
| `password_digest`  | string        | not null                   |
| `session_token`    | string        | not null, indexed, unique  |
| `created_at`       | datetime      | not null                   |
| `updated_at`       | datetime      | not null                   |

+ index on `username`, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `Lists`

| column name    | data type   | details
|:--------------:|:-----------:|:-------------------------------|
| `id`           | integer     | not null, primary key          |
| `user_id`      | integer     | not null, foreign key, indexed |
| `title`        | string      | not null                       |
| `created_at`   | datetime    | not null                       |
| `updated_at`   | datetime    | not null                       |

+ `user_id` references `user`
+ index on `username`

## Tasks

| column name    | data type   | details                         |
|:--------------:|:-----------:|:--------------------------------|
| `id`           | integer     | not null, primary key           |
| `list_id`      | integer     | not null, foreign key, indexed  |
| `task_name`    | string      | not null                        |
| `start`        | date        |                                 |
| `due`          | date        |                                 |
| `notes`        | string      |                                 |
| `completed`    | boolean     | not null                        |
| `created_at`   | datetime    | not null                        |
| `updated_at`   | datetime    | not null                        |

+ `list_id` references `list`
+ index on `list_id`

## Tags

| column name    | data type   | details                         |
|:--------------:|:-----------:|:--------------------------------|
| `id`           | integer     | not null, primary key           |
| `tag_id`       | integer     | not null, foreign key, indexed  |
| `list_id`      | integer     | not null, foreign key, indexed  |
| `user_id`      | integer     | not null, foreign key, indexed  |
| `tag_name`     | string      | not null                        |
| `task_id`      | integer     |                                 |
| `created_at`   | datetime    | not null                        |
| `updated_at`   | datetime    | not null                        |

+ `tag_id` references `tag`
+ `list_id` references `list`
+ `user_id` references `user`
+ index on `tag_id`
+ index on `list_id`
