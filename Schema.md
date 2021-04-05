# Postgres Database Schema

## `users`
| column name       | datatype | details                   |
|-------------------|----------|---------------------------|
| `id`              | int      | not null, primary key     |
| `username`        | string   | not null, indexed, unique |
| `password_digest` | string   | not null, indexed         |
| `session_token`   | string   | not null, indexed, unique |
| `fname`           | string   | not null                  |
| `lname`           | string   | not null                  |
| `email`           | string   | not null, indexed, unique |
| `address`         | string   |                           |
| `phone`           | string   |                           |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

## `accounts`
| column name     | datatype | details                          |
|-----------------|----------|----------------------------------|
| `id`            | int      | not null, primary key            |
| `acct_num       | int      | not null                         |
| `routing_num`   | int      | not null                         |
| `account_type`  | string   | not null                         |
| `user_id`       | integer  | not null, indexed, foreign key   |
| `external`      | boolean  | not null                         |
| `balance`       | float    |                                  |
| `interest_rate` | float    |                                  |
| `transfer_limit | integer  |                                  |
| `created_at`    | datetime | not null                         |
| `updated_at`    | datetime | not null                         |
* `user_id` references `users`

## `transfers`
| column name    | datatype | details               |
|----------------|----------|-----------------------|
| `id`           | integer  | not null, primary key |
| `from_acct_id` | integer  | not null, foreign key |
| `to_acct_id`   | integer  | not null, foreign key |
| `amount`       | float    | not null              |
| `memo`         | string   |                       |
| `created_at`   | datetime | not null              |
| `updated_at`   | datetime | not null              |
* `from_acct_id` references `accounts`
* `to_acct_id` references `accounts`