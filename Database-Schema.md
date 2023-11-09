Database Schema

## `users`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:--------------------------|
`id` | bigint | not null, primary key
`fname` | string | not null
`lname` |string |
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null


* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many `:reviews`
* has_many `:cart_items`

## `items`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:--------------------------|
`id` | bigint | not null, primary key
`name` | string | not null, indexed
`price` | float | not null
`category` | string | 
`created_at` | datetime | not null
`updated_at` | datetime | not null

* has_many `:reviews`
* has_many `:carts`

## `cart_items`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:--------------------------|
`id` | bigint | not null, primary key
`user_id` | bigint | not null, indexed, foreign key
`item_id` | bigint | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* belongs_to `:items`
* belongs_to `:user`

## `reviews`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:--------------------------|
`id` | bigint | not null, primary key
`body` | text | not null
`rating` | int | not null
`user_id` | bigint | not null, indexed, foreign key
`item_id` | bigint | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* belongs_to `:user`
* belongs_to `:item`












