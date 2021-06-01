# Postgres Database Schema
## `users`

| **column name**     | **data type** | **details**            |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     | 
| `firstname`           | string    | not null| 
| `lastname`           | string    | not null|   
| `email`           | string    | not null, indexed, unique | 
| `password_digest` | string    | not null                  |   
| `session_token`   | string    | not null, indexed, unique |  
| `created_at`      | datetime  | not null                  | 
| `updated_at`      | datetime  | not null                  |  
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `businesses`

| **column name** | **data type** | **details**                        |  
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          | 
| `owner_id`     | integer   | not null, indexed, foreign key |   
| `owner_id`     | integer   | not null, indexed, foreign key |
| `owner_id`     | integer   | not null, indexed, foreign key |      
| `created_at`  | datetime  | not null                       |    
| `updated_at`  | datetime  | not null                       |  
* `owner_id` references `users`
* index on `owner_id`

## `reviews`

| **column name** | **data type** | **details**                        |  
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |   
| `title`       | string    | not null          |   
| `body`        | string    | not null                       |   
| `author_id`   | integer   | not null, indexed, foreign key | 
| `business_id` | integer   | not null, indexed, foreign key |    
| `created_at`  | datetime  | not null                       |   
| `updated_at`  | datetime  | not null                       |  
* `author_id` references `users`
* index on `author_id`
* `business_id` references `business`
* index on `business_id`