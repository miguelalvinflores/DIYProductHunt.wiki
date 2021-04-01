[DIY Product Hunt Schema](https://dbdiagram.io/d/60625807ecb54e10c33dd7dd)
# Database Schema
## ```users```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | integer    | not null, primary key|
| user_name   | string      | not null, unique |
|profile_pic_url| string    | |
|email        | string      | not null, indexed, unique|
|hashedPW     | string      | not null |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |

+ index on ```email, unique : true```

## ```products```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
|product_name | string      | not null, unique |
|photo_url    | string      | |
| summary     | string      | not null, |
|full_desciption| text      | not null |
|user_id      | integer     | not null, foreign key |

+ ```user_id``` references ```users``` table
## ```comments```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
| user_id