## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null,primary key      |
| `user_name`       | string    | not null,unique           |
| `email`           | string    | not null, unique          |
| `hashed_password` | binary    | not null                  | 
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  | 