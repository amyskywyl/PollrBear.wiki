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
| `question_body`      | string    | not null                       |
| `question_type`      | string    | not null                       |
| `active`             | boolean   | not null                       |
| `group_id`           | integer   | not null, indexed, foreign key |
| `next_id`            | integer   | not null, indexed, foreign key |
| `previous_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `group_id` references `groups`
+ `previous_id` references `questions` 
+ `next_id` references `questions`
+ index on `group_id`
  
## `answers`
| column name            | data type | details                        |
|:-----------------------|:---------:|:-------------------------------|
| `id`                   | integer   | not null, primary key          |
| `answer_body`          | string    | not null                       |
| `choice_id`            | integer   | not null, indexed, foreign key |   
| `cookie_session_token` | string    | not null, indexed, unique      |          
| `created_at`           | datetime  | not null                       |
| `updated_at`           | datetime  | not null                       |

+ `choice_id` references `choices` 
+ index on `choice_id` 
+ index on `cookie_session_token, unique: true`

## `choices`
| column name               | data type | details                        |
|:--------------------------|:---------:|:-------------------------------|
| `id`                      | integer   | not null, primary key          |
| `choice_body`             | string    | not null                       |
| `question_id`             | integer   | not null, indexed, foreign key |   
| `next_id`                 | integer   | not null, indexed, foreign key |
| `previous_id`             | integer   | not null, indexed, foreign key |        
| `created_at`              | datetime  | not null                       |
| `updated_at`              | datetime  | not null                       |

+ `question_id` references `questions` 
+ `previous_id` references `choices` 
+ `next_id` references `choices` 
+ index on `question_id, unique: true`