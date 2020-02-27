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


**`documents`**

| Column Name | Data Type |        Details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|    format   |   string  |        not null       |
|    title    |   string  |   not null, indexed   |
| description |   string  |        not null       |
|    author   |   string  |   not null, indexed   |
|    length   |  interger |        not null       |
|  publisher  |   string  |   not null, indexed   |
|    rating   |   float   |                       |
|  created_at |  datetime |        not null       |
|  updated_at |  datetime |        not null       |


**`reading list`**

| Column Name | Data Type |        Details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|   user_id   |  integer  | not null, foreign key |
| document_id |  integer  | not null, foreign key |