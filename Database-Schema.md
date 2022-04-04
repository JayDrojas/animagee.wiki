<img width="862" alt="Screen Shot 2022-04-04 at 10 35 35 AM" src="https://user-images.githubusercontent.com/86801740/161600253-d440ac69-3dcb-4b29-90eb-374f93ac448c.png">

## `Users`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userName    | string    | not null, unique          |
| email       | string    | not null, unique          |
| hashedPassword    | string    | not null                  |

