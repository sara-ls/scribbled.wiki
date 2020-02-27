**`users`**

|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        id       |  integer  |   not null, primary key   |
|     username    |   string  | not null, indexed, unique |
|      email      |   string  | not null, indexed, unique |
|    full_name    |   string  |          not null         |
| password_digest |   string  |          not null         |
|  session_token  |   string  | not null, indexed, unique |
|    created_at   |  datetime |          not null         |
|    updated_at   |  datetime |          not null         |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


**`documents`**

| Column Name | Data Type |        Details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|    format   |   string  |        not null       |
|    title    |   string  |   not null, indexed   |
| description |   string  |        not null       |
|    author   |   string  |   not null, indexed   |
|    length   |  interger |        not null       |
|  publisher  |   string  |        not null       |
|    rating   |   float   |                       |
|  created_at |  datetime |        not null       |
|  updated_at |  datetime |        not null       |

* index on `title, unique: true`
* index on `author, unique: true`


**`reading list`**

| Column Name | Data Type |        Details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|   user_id   |  integer  | not null, foreign key |
| document_id |  integer  | not null, foreign key |

* user_id references `users`
* document_id references `documents`