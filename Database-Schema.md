# Database Schema

## users

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| full_name   | Text        |     not null          |
| created_at  | timestamp   |        not null       |
| email       | text        |   unique, not null    |
| password    | text, binary|        not null       |
| screen_name | Text        |   unique, not null    |


***
## games

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| name        | text        | unique, not null      |
| genre       | text        |     not null          |
| created_at  | timestamp   |        not null       |


***

## games list

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| user_id     | integer     | references users (id) |
| game_id     | integer     | references games (id) |
| have_played | boolean     |        not null       |


***

## reviews

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| content     | text        | not null              |
| user_id     | integer     | references users (id) |
| game_id     | integer     | references games (id) |

***

## likes

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| user_id     | integer     | references users (id) |
| game_id     | integer     | references games (id) |
| like        | boolean     |                       |
