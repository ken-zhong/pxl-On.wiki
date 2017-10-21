# Database Schema

## CORE SCHEMAS

### `users`

column name | data type | details
---|---|---
username | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
profile_image | integer | foreign key
created_at | datetime | not_null
updated_at | datetime | not_null
* profile image refers to photos

### `photos`

column name | data type | details
---|---|---
title | string | not_null
description | text | not_null
image_link | string | not_null 
author_id | integer | not_null, foreign_key
created_at | datetime | not_null
updated_at | datetime | not_null

### `follows`
column name | data type | details
---|---|---
follower_id | integer | not_null, foreign_key 
followee_id | integer | not_null, foreign_key
created_at | datetime | not_null
updated_at | datetime | not_null

## BONUS SCHEMAS

## `favorites/likes`
column name | data type | details
---|---|---
created_at | datetime | not_null
updated_at | datetime | not_null
photo_id | integer | not_null
user_id | integer | not_null

### `comments`
column name | data type | details
---|---|---
commentable_id | int | foreign_key, polymorphic_association
parent_comment_id | integer | foreign_key
text | text | not_null
author_id | integer | not_null, foreign_key
created_at | datetime | not_null
updated_at | datetime | not_null
* comments belong to either photos or users