
![Mira dbdiagram](https://user-images.githubusercontent.com/95706331/168136544-13f4290b-a363-4715-9641-c39e71f21c96.png)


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
| submitter_id | integer | not null, foreign key |
| assignee_id | integer | foreign key |
| project_id | integer   | not null, foreign key           |
| project_idx | integer   | not null, calculated at creation |
| title | string (255) | not null |
| body | text |  |
| type_id | integer | not null, foreign key |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* `user_id` references `Users` table
* `project_id` references `Projects` table
* `type_id` references `IssueTypes` table
* `assignee_id` references `Users` table


## `JoinIU`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| issue_id        | integer   | not null, foreign key |
| user_id   | integer   | not null, foreign key |

* `issue_id` references `Issues` table
* `user_id` references `Users` table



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

