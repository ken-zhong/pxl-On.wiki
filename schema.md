# Database Schema

## CORE SCHEMAS

### `users`

column name | data type | details
---|---|---
username | string | not null

  username: string
  email: string
  password_digest: string
  profile_image: int (foreign key)


### `photos`
  title: string
  description: text
  image_link: string
  author_id: int (foreign key)
}

follows: {
  follower_id: int (foreign key)
  followee_id: int (foreign key)
}


## BONUS SCHEMAS

comments: {
  photo/user_id: int (foreign key) (polymorphic association)
  parent_comment: int (foreign key)
  text: string
  author_id: (foreign key)
}

favorites/likes: {
  photo_id: int (foreign key)
  user_id: int (foreign key)
}