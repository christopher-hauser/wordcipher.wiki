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

* `friender` references `users` table
* `friendee` references `users` table

## `challenges`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| challengerId | integer | not null         |
| recipientId | integer | not null |
| word | string(5)    | not null |
| status | string | not null |

* `challengerId` references `users` table
* `recipientId` references `users` table

## `lists`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| userId | integer | not null         |
| name | string    | not null |

* `userId` references `users` table

## `words`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| userId | integer | not null |
| listId | integer | not null |
| word | string(5)    | not null |

* `userId` references `users` table
* `listId` references `lists` table

## `completedGames`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| userId | integer | not null |
| challengerId | integer | |
| word | string(5) | not null |
| attempts | integer | not null | 
| win| boolean | not null | 
| pointsAwarded | integer | not null |

* `userId` references `users` table
* `challengerId` references `users` table


