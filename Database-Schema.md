![Database Schema](https://github.com/josephjyang/show-me-my-money/blob/main/show-me-my-money.png)


## users
| Column name    | Data Type     | Details                   |
| -------------- | ------------- | ------------------------- |
| id             | integer       | not null, PK              |
| first_name     | string        | not null                  |
| last_name      | string        | not null                  |
| username       | string        | not null, unique          |
| email          | string        | not null, indexed, unique |
| hashed_password| string.binary | not null                  |
| created_at     | timestamp     | not null                  |
| updated_at     | timestamp     | not null                  |

## friends
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| user1_id      | integer       | not null, FK              |
| user2_id      | integer       | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `user1_id` references `users` table
* `user2_id` references `users` table

## friend_requests
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| sender_id     | integer       | not null, FK              |
| recipient_id  | integer       | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `sender_id` references `users` table
* `recipient_id` references `users` table

## transactions
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| payer_id      | integer       | not null, FK              |
| payee_id      | integer       | not null, FK              |
| creator_id    | integer       | not null, FK              |
| amount        | decimal       | not null                  |
| details       | text          | not null                  |
| paid          | Boolean       | not null                  |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `payer_id` references `users` table
* `payee_id` references `users` table
* `creator_id` references `users` table


## comments
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| user_id       | integer       | not null, FK              |
| transaction_id| integer       | not null, FK              |
| content       | text          | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `user_id` references `users` table
* `transaction_id` references `transactions` table

## likes
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| user_id       | integer       | not null, FK              |
| transaction_id| integer       | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `user_id` references `users` table
* `transaction_id` references `transactions` table
