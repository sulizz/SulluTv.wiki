## `Users Table`
| column name | data type	  | details |
| :------------ |:---------------:| -----:|
| `id`          | integer         | not null,primary key |
| `email`       |string         |   not null, indexed, unique |
| `username`       |string        | not null,indexed,unique |
| `password_digest` | string        |    not null |
| `session_token`       |string         |   not null, indexed |
| `profile_pic_url`       |string         |   not null, indexed |
| `created_at`       |datetime         |   not null |
| `updated_at`       |datetime         |   not null |

index on `email, unique: true`   
index on `username, unique: true`   
index on `profile_pic_url`    
index on `session_token, unique: true`


## `Videos Table`

| column name | data type	  | details |
| :------------ |:---------------:| -----:|
| `id`          | integer         | not null,primary key |
| `title`       |string           |   not null |
| `description`       |string        | not null, |
| `url` | string        |    not null,indexed |
| `uploder_id`       |integer        |   not null, indexed,foreign key |
| `created_at`       |datetime         |   not null |

`uploder_id` references `User Table`  
index on `uploader_id, unique: true`   


## `Likes Table`
| column name | data type	  | details |
| :------------ |:---------------:| -----:|
| `id`          | integer         | not null,primary key |
| `liker_id`       |integer           |   not null,indexed foreign_key |
| `video_id`       |integer        | not null,indexed, foreign_key |

`user_id` references `Users Table`  
`video_id` references `Videos Table`  
index on `[liker_id, video_id] unique: true` 


## `Comments Table`
| column name | data type	  | details |
| :------------ |:---------------:| -----:|
| `id`          | integer         | not null,primary key |
| `body`       |string        | not null, |
| `author_id`       |integer           |   not null,indexed, foreign_key |
| `video_id`       |integer        | not null, indexed, foreign_key |
| `created_at`       |datetime         |   not null |
| `updated_at`       |datetime         |   not null |


`author_id` references `Users Table`  
`video_id` references `Videos Table`  
index on `[author_id, video_id] unique: true` 

