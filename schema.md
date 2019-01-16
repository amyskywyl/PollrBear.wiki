# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `groups`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `question_id`        | integer   | not null, indexed, foreign key |   
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `question_id` references `questions`
+ index on `user_id`
+ index on `question_id`
  
## `questions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `question_type`      | integer   | not null                       |
| `active`             | boolean   | not null                       |
| `group_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `group_id` references `groups`
+ index on `group_id`
  
## `responses`
| column name            | data type | details                        |
|:-----------------------|:---------:|:-------------------------------|
| `id`                   | integer   | not null, primary key          |
| `answer`               | string    | not null                       |
| `possible_response_id` | integer   | not null, indexed, foreign key |   
| `session_token`        | string    | not null, indexed, unique      |          
| `created_at`           | datetime  | not null                       |
| `updated_at`           | datetime  | not null                       |

+ `possible_response_id` references `possible_responses` 
+ index on `possible_response_id` 
+ index on `session_token, unique: true`

## `possible_responses`
| column name               | data type | details                        |
|:--------------------------|:---------:|:-------------------------------|
| `id`                      | integer   | not null, primary key          |
| `possible_responses_body` | string    | not null                       |
| `question_id`             | integer   | not null, indexed, foreign key |           
| `created_at`              | datetime  | not null                       |
| `updated_at`              | datetime  | not null                       |

+ `question_id` references `questions` 
+ index on `question_id, unique: true`

## `active_polls`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `question_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `question_id` references `questions`
+ index on [:question_id, :user_id], unique: true
+ index on `user_id, unique: true`

// We don't need a separate index for question_id because the first index adds it for us.