[DIY Product Hunt Schema](https://dbdiagram.io/d/60625807ecb54e10c33dd7dd)
# Database Schema
<img src="https://slack-imgs.com/?c=1&o1=ro&url=https%3A%2F%2Fcdn.holistics.io%2Fimages%2Fdbdiagram-twitter.png"
     alt="Markdown Monster icon"
     style="float: left; margin-right: 10px;" />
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
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |

+ ```user_id``` references ```users``` table

## ```comments```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
| content     | text        | not null |
|user_id      | integer     | not null, foreign key |
|product_id   | integer     | not null, foreign key |
| was_edited  | boolean     | not null |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |
+ ```user_id``` references ```users``` table
+ ```product_id references ```products``` table

## ```upvote```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
|number_of_votes| integer   | not null |
|user_id      | integer     | not null, foreign key |
|product_id   | integer     | not null, foreign key |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |
+ ```user_id``` references ```users``` table
+ ```product_id references ```products``` table

## ```categories```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
|category_name| string      | not null, unique |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |

## ```category_product_joins```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
|category_id  | integer     | not null, foreign key |
|product_id   | integer     | not null, foreign key |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |
+ ```category_id``` references ```categories``` table
+ ```product_id``` references ```products``` table
## ```subscriptions```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
|user_id      | integer     | not null, foreign key |
|category_id  | integer     | not null, foreign key |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |
+ ```user_id``` references ```users``` table
+ ```category_id``` references ```categories``` table