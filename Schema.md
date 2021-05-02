# Postgres Database Schema

## USERS 

| column name | data type | details |
| ----------- | ----------- |----------- |
| id | integer | not null, unique |
| username | string | not null, indexed |
| email | string | not null, indexed, unique |
| password digest | string | not null |
| session token | string | not null, indexed, unique |
| created_at | dateTime | not null |
| updated_at | dateTime | not null |

 * index on email, unique: true, null: false
 * index on name
 * index on session_token, unique: true

## FRIENDS

| column name | data type | details |
| ----------- | ----------- |----------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| friend_id | integer | not null, foreign key  |
| created_at | dateTime | not null |
| updated_at | dateTime | not null |

 * index on user_id, null: false
 * index on friend_id, null: false 

## GENERATE EXPENSES
| column name | data type | details |
| ----------- | ----------- |----------- |
| id | integer | not null, primary key |
| expense | float | not null|
| body | string | not null|
| author_id | integer | not null, foreign key |
| expense_date | date | not null|
| share | integer | not null|
| paid | boolean | default: false|
| created_at | dateTime | not null |
| updated_at | dateTime | not null |

 *index on author_id, null: false

## GROUP EXPENSES TOTAL AND SPLIT 

| column name | data type | details |
| ----------- | ----------- |----------- |
| id | integer | not null, primary key |
| split_amount | float | not null|
| receiver_id | integer | not null, foreign key|
| receiver_paid | boolean | default: false|
| created_at | dateTime | not null |
| updated_at | dateTime | not null |

 * index on id(expense id), null: false
 * index on receiver_id , null: false

