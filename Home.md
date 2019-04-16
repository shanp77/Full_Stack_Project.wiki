# Database Schema

## Users
| column_name     | data_type     | details                 |
| -------------   |:-------------:|-----------------------  |
| id              | integer       | not null, primary key   |
| username        | string        | not null,indexed, unique|
| email           | string        | not null, unique        |
| password_digest | string        | not null                |
| session_token   | string        | not null,indexed,unique |
| created at      | datetime      | not null                |
| updated at      | datetime      | not null                |

* index on username, unique: true
* index on session_token, unique: true

## Artists
| column_name     | data_type     | details                 |
| -------------   |:-------------:|-----------------------  |
| id              | integer       | not null, primary key   |
| name            | string        | not null,indexed, unique|
| user  _id       | integer       | not null                |
| artist_img_url  | string        |                         |
| banner_img      | string        |                         |
| created at      | datetime      | not null                |
| updated at      | datetime      | not null                |

* index on [name, user_id], unique: true
* index on user_id, unique: true
* index on name, unique: true

## Albums
| column_name     | data_type     | details                 |
| -------------   |:-------------:|-----------------------  |
| id              | integer       | not null, primary key   |
| name            | string        | not null,indexed, unique|
| artist_id       | integer       | not null                |
| release_date    | date          | not null                |
| album_art       | string        |                         |
| created at      | datetime      | not null                |
| updated at      | datetime      | not null                |

* index on [name, artist_id], unique: true


## Tracks
| column_name     | data_type     | details                 |
| -------------   |:-------------:|-----------------------  |
| id              | integer       | not null, primary key   |
| title           | string        | not null,indexed, unique|
| album _id       | integer       | not null, foreign key   |
| ord             | integer       | not null                |
| lyrics          | text          |                         |
| created at      | datetime      | not null                |
| updated at      | datetime      | not null                |

* index on [title, album_id], unique: true

## AlbumTags
| column_name     | data_type     | details                 |
| -------------   |:-------------:|-----------------------  |
| id              | integer       | not null, primary key   |
| album _id       | integer       | not null, foreign key   |
| tag_id          | integer       | not null, foreign key   |
| created at      | datetime      | not null                |
| updated at      | datetime      | not null                |

* index on [album_id, tag_id], unique true

## Tags
| column_name     | data_type     | details                 |
| -------------   |:-------------:|-----------------------  |
| id              | integer       | not null, primary key   |
| category        | string        | not null, unique        |

index on category, unique: true