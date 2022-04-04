
<img width="617" alt="Screen Shot 2022-04-04 at 11 10 59 AM" src="https://user-images.githubusercontent.com/86801740/161605512-3cfccbd8-7256-482a-b5d7-e7c7ac259f75.png">

## `Users`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userName       | string    | not null, unique          |
| firstName       | string    | not null        |
| lastName       | string    | not null        |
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