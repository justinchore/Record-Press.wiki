##  artists
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| artistname      | string    | not null, indexed         |
| fan_account     | string    | indexed                   |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| location        | string    | not null                  |
| genre           | string    |                           |
| tags            | string    |                           |

* index on artistname
* index on email, unique: true 
* index on session_token, unique: true 

## fans
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| artist_acc_id   | string    | indexed                   |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| location        | string    | not null                  |

* index on artistname
* index on email, unique: true 
* index on session_token, unique: true 
* artist_acc_id reference artists

## tracks
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| album_id    | string    | optional, foreign     |
| artist_id   | string    | not null, foreign     |
| genre       | string    | not null, indexed     |
| tags        | string    | optional              |
| lyrics      | string    | optional              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
| title       | string    | not null, indexed     |
| duration    | string    | not null              |
| plays       | integer   | not null              |
| price       | float     | not null              |
| song_artwork| url       | optional              |
| song_notes  | string    | optional              |  
| credits     | string    | optional              |  
| public      | boolean   | not null              |
 
* album_id references albums
* artist_id references artists
* index on title

## albums 
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| artist_id     | integer   | not null, foreign     |
| album_notes   | string    | optional              |
| release_date  | datetime  | not null              |
| genre         | string    | not null              |
| album_artwork | url       | optional              |
| created_at    | datetime  | not null              |
| public        | boolean   | not null              |
| updated_at    | datetime  | not null              |
| plays         | integer   | not null              |
| credits       | string    | optional              |
| title         | string    | not null              |

* artist_id references artists
* index on title

## wishlist 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| owner_id    | integer   | not null, unique      |


