![](https://github.com/jdrichardsappacad/mod-5-extra-resources/blob/main/assets/dbschemas/flickr.jpg?raw=true)

## `Users`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userName    | string    | not null, unique          |
| email       | string    | not null, unique          |
| hashedPassword    | string    | not null                  |
