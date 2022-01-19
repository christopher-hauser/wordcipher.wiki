## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| email           | string    | not null, unique |
| bio  | string | |
| hashed_password | string    | not null, unique |


## `friends (join table)`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| friender        | integer   | not null   |
| friendee        | integer   | not null |

## `challenges`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| challengerId | integer | not null         |
| recipientId | integer | not null |
| word | string(5)    | not null |

## `lists`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| userId | integer | not null         |
| name | string    | not null |

## `words`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| userId | integer | not null |
| listId | integer | not null |
| word | string(5)    | not null |