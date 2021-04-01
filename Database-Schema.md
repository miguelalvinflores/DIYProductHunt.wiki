[DIY Product Hunt Schema](https://dbdiagram.io/d/60625807ecb54e10c33dd7dd)
# Database Schema
## ```users```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | interger    | not null, primary key|
| user_name   | string      | not null, unique |
|profile_pic_url| string    | |
|email        | string      | not null, indexed, unique|
|hashedPW     | string      | not null |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |

