Database Schema

## Users

column name | data type | details
-- | -- | --
id | bigint | not null, primary key
email | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null


* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many :reviews
* has_one :cart

## Items

column name | data type | details
-- | -- | --
id | bigint | not null, primary key
name | string | not null, indexed
price | bigint | not null
category | string | 
created_at | datetime | not null
updated_at | datetime | not null

* has_many :reviews
* belongs_to :cart 

## Carts

column name | data type | details
-- | -- | --
id | bigint | not null, primary key
user_id | string | not null, indexed
created_at | datetime | not null
updated_at | datetime | not null

* has_many: items
* belongs_to: user

## Reviews

column name | data type | details
-- | -- | --
id | bigint | not null, primary key
content | text | not null
rating | int | not null
user_id | bigint | not null, indexed
item_id | bigint | not null, indexed
created_at | datetime | not null
updated_at | datetime | not null

* belongs_to: user
* belongs_to: item














