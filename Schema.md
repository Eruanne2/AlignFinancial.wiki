# Postgres Database Schema

## `users`
| column name     | datatype | details                   |
|-----------------|----------|---------------------------|
| id              | int      | not null, primary key     |
| username        | string   | not null, indexed, unique |
| password_digest | string   | not null, indexed         |
| session_token   | string   | not null, indexed, unique |
| fname           | string   | not null                  |
| lname           | string   | not null                  |
| email           | string   | not null, indexed, unique |
| address         | string   |                           |
| phone           | string   |                           |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

## `accounts`
| column name   | datatype | details                   |
|---------------|----------|---------------------------|
| id            | int      | not null, primary key     |
| account_type  | string   | not null                  |
| account_num   | integer  | not null, indexed, unique |
| user_id       | integer  | not null, indexed         |
| interest_rate | float    | not null                  |
| balance       | float    | not null                  |
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |

## `transactions`
| column name  | datatype | details               |
|--------------|----------|-----------------------|
| id           | integer  | not null, primary key |
| from_acct_id | integer  | not null              |
| to_acct_id   | integer  | not null              |
| amount       | float    | not null              |
| external     | boolean  | not null              |
| memo         | string   |                       |
| created_at   | datetime | not null              |
| updated_at   | datetime | not null              |