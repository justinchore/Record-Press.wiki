##  User
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | optional, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| location        | string    | not null                  |
| is_artist       | boolean   | not null                  |
| artistName      | string    | not null(only if is_artist|


* index on artistname
* index on email, unique: true 
* index on session_token, unique: true 

## tracks
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| artist_id   | string    | not null, foreign     |
| lyrics      | string    | optional              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
| title       | string    | not null, indexed     |
| duration    | string    | not null              |
| song_artwork| url       | optional              |
| song_notes  | string    | optional              |  
| credits     | string    | optional              |  
| public      | boolean   | not null              |
| track_order | integer   | not null              |


 
* album_id references albums
* artist_id references artists
* index on title

## albums 
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign     |
| artistName    | String    | not null, foreign     |
| album_notes   | string    | optional              |
| release_date  | datetime  | not null              |
| album_artwork | url       | optional              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |
| credits       | string    | optional              |
| title         | string    | not null              |

* artist_id references artists
* index on title

## genres
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| genre_name  | string    | not null, unique      |

## genre-joins
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| genre_id    | integer   | not null,             |
| generable_id| integer   | not null,             |
| generable_ty| string    | not null,             |
| created_at  | time      | not null,             |
| updated_at  | time      | not null,             |


