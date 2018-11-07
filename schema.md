# Database Schema


## ``users``

| column name         | data type | details                       |
|---------------------|-----------|-------------------------------|
| ``id``              | integer   | not null, primary key         |
| ``email``           | string    | not null, indexed, unique     |
| ``username``        | string    | not null, indexed, unique     |
| ``session_token``   | string    | not null, indexed, unique     |
| ``password_digest`` | string    | not null, indexed             |
| ``created_at``      | datetime  | not null                      |
| ``updated_at``      | datetime  | not null                      |


## ``videos``

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``title``       | string    | not null, indexed              |
| ``url``         | string    | not null, unique               |
| ``description`` | text      | not null                       |
| ``channel_id``  | integer   | not null, indexed, foreign key |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |


## ``channels``

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``name``        | string    | not null, indexed              |
| ``youtuber_id`` | integer   | not null, indexed, foreign key |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |


## ``subscriptions``

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| ``id``         | integer   | not null, primary key          |
| ``user_id``    | integer   | not null, indexed, foreign key |
| ``channel_id`` | integer   | not null, indexed, foreign key |
| ``created_at`` | datetime  | not null                       |
| ``updated_at`` | datetime  | not null                       |


## ``likes``

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ``id``         | integer   | not null, primary key |
| ``user_id``    | integer   | not null, foreign key |
| ``video_id``   | integer   | not null, foreign key |
| ``created_at`` | datetime  | not null              |
| ``updated_at`` | datetime  | not null              |


## ``dislikes``

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ``id``         | integer   | not null, primary key |
| ``user_id``    | integer   | not null, foreign key |
| ``video_id``   | integer   | not null, foreign key |
| ``created_at`` | datetime  | not null              |
| ``updated_at`` | datetime  | not null              |


##  ``comments``

| column name           | data type | details               |
|-----------------------|-----------|-----------------------|
| ``id``                | integer   | not null, primary key |
| ``body``              | text      | not null              |
| ``parent_comment_id`` | integer   | foreign key           |
| ``author_id``         | integer   | not null, foreign key |
| ``video_id``          | integer   | not null, foreign key |
| ``created_at``        | datetime  | not null              |
| ``updated_at``        | datetime  | not null              |


## ``upvotes``

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ``id``         | integer   | not null, primary key |
| ``comment_id`` | integer   | not null, foreign key |
| ``user_id``    | integer   | not null, foreign key |
| ``created_at`` | datetime  | not null              |
| ``updated_at`` | datetime  | not null              |


## ``downvotes``

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ``id``         | integer   | not null, primary key |
| ``comment_id`` | integer   | not null, foreign key |
| ``user_id``    | integer   | not null, foreign key |
| ``created_at`` | datetime  | not null              |
| ``updated_at`` | datetime  | not null              |