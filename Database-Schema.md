
![Mira dbdiagram](https://user-images.githubusercontent.com/95706331/168165994-3b7e4822-e391-41ee-8732-74a154e33c60.png)


# **Database Schema**

## `Users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| email          | string    | not null, indexed, unique |
| hashed_password | string    | not null |
| display_name    | string (50) | not null          |
| avatar_url      | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


## `Projects`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id | integer | not null, primary key |
| name | string (50) | not null |
| key | string (5) | not null |

## `JoinUP`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| user_id        | integer   | not null, foreign key |
| project_id | integer   | not null, foreign key |

* `user_id` references `Users` table
* `project_id` references `Projects` table


## `IssueTypes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| type | string (50) | not null, indexed |
| description | text | not null |


## `Statuses`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| status | string (50) | not null |
| adjacency_list | string | not null |



## `Issues`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| project_id | integer   | not null, foreign key           |
| project_idx | integer   | not null, calculated at creation |
| title | string (255) | not null |
| body | text |  |
| type_id | integer | not null, foreign key |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* `project_id` references `Projects` table
* `type_id` references `IssueTypes` table



## `Roles`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id        | integer   | primary key, not null |
| role   | string(20)   | unique, not null |



## `JoinIU`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| issue_id        | integer   | primary key, not null, foreign key |
| user_id   | integer   | primary key, not null, foreign key |
| role_id   | integer   | not null, foreign key |

* `issue_id` references `Issues` table
* `user_id` references `Users` table
* `role_id` references `Roles` table



## `StatusChanges`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id   | integer   | not null, primary key |
| user_id   | integer   | not null, foreign key |
| issue_id        | integer   | not null, foreign key |
| status_id   | integer   | not null, foreign key |
| created_at      | datetime  | not null                  |

* `user_id` references `Users` table
* `issue_id` references `Issues` table
* `status_id` references `Statuses` table


## `Comments`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id | integer   | not null, primary key          |
| issue_id        | integer   | not null, foreign key |
| user_id        | integer   | not null, foreign key |
| body | text | not null |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* `issue_id` references `Issues` table
* `user_id` references `Users` table

