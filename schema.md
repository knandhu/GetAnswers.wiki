## `users`


| **column name**        | **data type**           | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `username`      | string      |   not null, indexed, unique |
| `email` | string      |    not null, indexed, unique |
|`password_digest` | string      |    not null |
| `session_token` | string      |    not null, indexed, unique |


  *  index on `username, unique: true`
  *  index on `email, unique: true`
  *  index on `session_token, unique: true`

## `questions`

| **column name**        | **data type**           | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `title`      | string      |   not null, indexed|
| `body` | string      |    not null |
|`owner_id` | integer      |    not null, foreign key |

  *  index on `title`
  *  index on `owner_id`
  *  `owner_id` references `users`

## `answers`

| **column name**        | **data type**           | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `response`      | string      |   not null |
| `question_id` | integer      |    not null, foreign key |
|`owner_id` | integer      |    not null, foreign key |

  *  `owner_id` references `users`
  *  `question_id` references `questions`
  *  index on `owner_id`
  *  index on `question_id`

## `votes`

| **column name**        | **data type**           | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `vote_type`      | string      |   not null |
| `vote`      | integer      |   not null |
| `question_id` | integer      | foreign_key  |
|`answer_id` | integer      |   foreign key |
|`owner_id` | integer      |    not null, foreign key |

 *  `owner_id` references `users`
 *  `question_id` references `questions`
 *  `answer_id` references `answers`
 *  index on `[:owner_id, :question_id, :answer_id], unique: true`

##### model constraint
 *  `vote_type` inclusion: { in: [question answer],
    message: "%{value} is not a valid type" }
 *  `vote` inclusion: { in: [1 0 -1],
    message: "%{value} is not a valid vote" }

## `tags`

| **column name**        | **data type**           | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `name`      | string      |   not null |

## `taggings`

| **column name**        | **data type**           | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `tag_id`      | integer      |   not null, foreign_key |
| `question_id` | integer      | not null, foreign_key  |

 *  `tag_id` references `tags`
 *  `question_id` references `questions`
 *  index on `tag_id`
 *  index on `question_id`


