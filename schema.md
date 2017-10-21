# Database Schema

## CORE SCHEMAS

### `users`

column name | data type | details
---|---|---
username | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
profile_image | int | foreign key
created_at | datetime | not_null
updated_at | datetime | not_null


### `photos`

column name | data type | details
---|---|---
created_at | datetime | not_null
updated_at | datetime | not_null

  title: string
  description: text
  image_link: string
  author_id: int (foreign key)


### `follows`
column name | data type | details
---|---|---
created_at | datetime | not_null
updated_at | datetime | not_null

  follower_id: int (foreign key)
  followee_id: int (foreign key)



## BONUS SCHEMAS

### `comments`
column name | data type | details
---|---|---
created_at | datetime | not_null
updated_at | datetime | not_null

  photo/user_id: int (foreign key) (polymorphic association)
  parent_comment: int (foreign key)
  text: string
  author_id: (foreign key)


## `favorites/likes`
column name | data type | details
---|---|---
created_at | datetime | not_null
updated_at | datetime | not_null
photo_id | integer | not_null
user_id | integer | not_null
