## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null,primary key      |
| `user_name`       | string    | not null,unique           |
| `email`           | string    | not null, unique          |
| `hashed_password` | binary    | not null                  | 
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on  `user_name, unique: true`
+ constraint on `user_name, unique:true  ` 
+ Sequelize hasMany `Self-Affirmations`  

## `Self_Affirmations`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `description`     | string    | not null                       |
| `userId`          | integer   |                                |

+ `userId` references `Users`

