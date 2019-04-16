# Database Schema

## Users
| column_name     | data_type     | details                 |
| -------------   |:-------------:|-----------------------  |
| id              | integer       | not null, primary key   |
| username        | string        | not null,indexed, unique|
| email           | string        | not null, unique        |
| artist_photo    | string        |                         |
| banner_image    | string        |                         |
| password_digest | string        | not null                |
| session_token   | string        | not null,indexed,unique |
| created at      | datetime      | not null                |
| updated at      | datetime      | not null                |

* index on username, unique: true
* index on session_token, unique: true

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

* index on name, unique: true


