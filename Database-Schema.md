# Schema

## **`users`**
| Column Name       | Data Type     | Details                        |
| ----------------- |:-------------:| ------------------------------:|
| `id`              | integer       | not null, primary key          |
| `email`           | string        | not null, indexed, unique       |
| `first_name`      | string        | not null, indexed               |
| `last_name`       | string        | not null, indexed               |
| `password_digest` | string        | not null                        |
| `session_token`   | string        | not null, indexed, unique       |
* has_many questions
* has_many answers

## **`questions`**
| Column Name       | Data Type     | Details                        |
| ----------------- |:-------------:| ------------------------------:|
| `id`              | integer       | not null, primary key          |
| `topic_id`        | integer       | not null, indexed, foreign key |
| `ask`             | string        | not null                       |
| `asker_id`        | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `asker_id` references `users` table
* belongs_to user
* has_many answers
* belongs_to topic

## **`answers`**
| Column Name       | Data Type     | Details                        |
| ----------------- |:-------------:| ------------------------------:|
| `id`              | integer       | not null, primary key          |
| `question_id`     | integer       | not null, indexed, foreign key |
| `answers`         | text          | not null                       |
| `responder_id`    | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `responder_id` references `users` table
* `question_id` references `questions` table
* belongs_to question
* belongs_to user
* has_many comments

## **`comments`**
| Column Name       | Data Type     | Details                        |
| ----------------- |:-------------:| ------------------------------:|
| `id`              | integer       | not null, primary key          |
| `answer_id`       | integer       | not null, indexed, foreign key |
| `body`            | text          | not null                       |
| `commenter_id`    | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `commenter_id` references `users` table
* `answer_id` references `answers` table
* belongs_to answer
* belongs_to user

## **`topics`**
| Column Name       | Data Type     | Details                        |
| ----------------- |:-------------:| ------------------------------:|
| `id`              | integer       | not null, primary key          |
| `name`            | string        | not null, indexed, unique      |
* has_many questions

# Bonus Schemas:

## **`response_shares`**
| Column Name       | Data Type     | Details                        |
| ----------------- |:-------------:| ------------------------------:|
| `id`              | integer       | not null, primary key          |
| `response_id`     | integer       | not null, indexed, foreign key |
| `viewer_id`       | integer       | not null, indexed, foreign key |
| `responder_id`    | string        | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `responder_id` references `users`
* `question_id` references `questions`
* index on `[:responder_id, :title_id], index: true`

## **`upvotes`**
| Column Name       | Data Type     | Details                        |
| ----------------- |:-------------:| ------------------------------:|
| `id`              | integer       | not null, primary key          |
| `viewer_id`       | integer       | not null, indexed, foreign key |
| `response_id`     | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* index on `[:response_id, :viewer_id], index: true`

## **`downvotes`**
| Column Name          | Data Type     | Details                        |
| -------------------- |:-------------:| ------------------------------:|
| `id`                 | integer       | not null, primary key          |
| `viewer_id`          | integer       | not null, indexed, foreign key |
| `downvoteable_type`  | string        | not null                       |
| `downvoteable_id`    | integer       | not null                       |
| `created_at`         | datetime      | not null                       |
| `updated_at`         | datetime      | not null                       |
* index on `[:downvoteable_type, :downvoteable_id], index: true`
* polymorphic table to downvote both: qu
