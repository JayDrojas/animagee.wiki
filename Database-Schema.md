<img width="793" alt="Screen Shot 2022-04-04 at 10 55 10 AM" src="https://user-images.githubusercontent.com/86801740/161603063-7c0d4758-584e-43ff-afba-ce4aa012d820.png">

## `Users`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userName       | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedPassword  | string    | not null                  |

## `Comments`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| imageId     | integer   | not null                  |
| comment     | string    | not null                  |
* `userId` references `Users` table

## `Images`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| imageUrl    | text      | not null                  |
| title       | string    | not null                  |
* `userId` references `Users` table

## `Albums`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| title     | string   | not null, foreign key     |
* `userId` references `Users` table
* `imageId` references `Images` table