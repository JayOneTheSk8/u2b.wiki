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

* index on ``username, unique: true``
* index on ``session_token, unique: true``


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

* ``channel_id `` references ``channels``
* index on ``title``
* index on ``channel_id``
* will have an ``#uploader`` association through ``channel_id`` 


## ``channels``

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``name``        | string    | not null, indexed              |
| ``youtuber_id`` | integer   | not null, indexed, foreign key |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |

* ``youtuber_id`` references ``users``
* index on ``name``
* index on ``youtuber_id`` 


## ``subscriptions``

| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| ``id``               | integer   | not null, primary key          |
| ``subscriber_id``    | integer   | not null, indexed, foreign key |
| ``channel_id``       | integer   | not null, indexed, foreign key |
| ``created_at``       | datetime  | not null                       |
| ``updated_at``       | datetime  | not null                       |

* ``subscriber_id`` references ``users``
* ``channel_id`` references ``channels``
* index on ``subscriber_id``
* index on ``[:channel_id, :subscriber_id], unique: true``


## ``likes``

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| ``id``         | integer   | not null, primary key          |
| ``user_id``    | integer   | not null, indexed, foreign key |
| ``video_id``   | integer   | not null, indexed, foreign key |
| ``created_at`` | datetime  | not null                       |
| ``updated_at`` | datetime  | not null                       |

* ``user_id`` references ``users``
* ``video_id`` references ``videos``
* index on ``user_id``
* index on ``[:video_id, :user_id], unique: true``


## ``dislikes``

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| ``id``         | integer   | not null, primary key          |
| ``user_id``    | integer   | not null, indexed, foreign key |
| ``video_id``   | integer   | not null, indexed, foreign key |
| ``created_at`` | datetime  | not null                       |
| ``updated_at`` | datetime  | not null                       |

* ``user_id`` references ``users``
* ``video_id`` references ``videos``
* index on ``user_id``
* index on ``[:video_id, :user_id], unique: true``


##  ``comments``

| column name           | data type | details                                |
|-----------------------|-----------|----------------------------------------|
| ``id``                | integer   | not null, primary key                  |
| ``body``              | text      | not null                               |
| ``parent_comment_id`` | integer   | indexed, foreign key                   |
| ``author_id``         | integer   | not null, indexed, foreign key         |
| ``video_id``          | integer   | not null, indexed, foreign key         |
| ``created_at``        | datetime  | not null                               |
| ``updated_at``        | datetime  | not null                               |

* ``parent_comment_id`` references ``comments``
* ``parent_comment_id`` is ``null`` for top level comments
* ``author_id`` references ``users``
* index on ``author_id``
* index on ``[:video_id, :author_id], unique: true``


## ``upvotes``

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| ``id``         | integer   | not null, primary key          |
| ``comment_id`` | integer   | not null, indexed, foreign key |
| ``user_id``    | integer   | not null, indexed, foreign key |
| ``created_at`` | datetime  | not null                       |
| ``updated_at`` | datetime  | not null                       |

* ``user_id`` references ``users``
* ``comment_id`` references ``comments``
* index on ``user_id``
* index on ``[:comment_id, :user_id], unique: true``


## ``downvotes``

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| ``id``         | integer   | not null, primary key          |
| ``comment_id`` | integer   | not null, indexed, foreign key |
| ``user_id``    | integer   | not null, indexed, foreign key |
| ``created_at`` | datetime  | not null                       |
| ``updated_at`` | datetime  | not null                       |

* ``user_id`` references ``users``
* ``comment_id`` references ``comments``
* index on ``user_id``
* index on ``[:comment_id, :user_id], unique: true``