# Postgres Database Schema

## `users`

column name | data type | details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email`	| string | not null, indexed, unique
`password_digest` | string | not null
`session_token`	| string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `posts`

column name | data type | details
----------- | --------- | -------
`id` | integer | not null, primary key
`title` | string | not null
`details` | string | null
`user_id` | integer | not null, foreign key
`image_url` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `[:title , :user_id], unique: true`
* `user_id` references `users`

## `follows`

column name | data type | details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id`| integer | not null, foreign key
`following_id` | integer | not null, foreign key

* index on `[:user_id, :following_id], unique: true`

## `likes`

column name | data type | details
----------- | --------- | -------
`id` | integer | not null primary key
`user_id` | integer | not null foreign key
`post_id` | integer | not null foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `[:chirp_id, :user_id], unique: true`