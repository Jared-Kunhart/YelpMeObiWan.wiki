![image](https://user-images.githubusercontent.com/89172742/161349081-ebca4996-f651-4b38-bd9f-e7e97bb20333.png)

# **Database Schema**

## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userName    | string    | not null, unique          |
| email       | string    | not null, unique          |
| password    | string    | not null                  |

## `Reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| review      | text      | not null              |
| rating      | int       | not null              |
| userId      | integer   | not null, foreign key |
| businessId  | integer   | not null, foreign key |


* `userId` references `Users` table
* `businessId` references `Business` table

## `Business`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| title         | varchar   | not null              |
| description   | text      | not null              |
| location      | varchar   | not null              |
| ownerId       | integer   | not null, foreign key |

* `ownerId` references `Users` table