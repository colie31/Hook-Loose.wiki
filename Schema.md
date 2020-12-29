# Postgres Database Schema

![Database Schema](https://github.com/colie31/Hook-Loose/blob/master/frontend/src/pics/databaseSchema/databaseSchema.png)

***
## `Users`

|  column name  |   data type   |   details     | 
| ------------- | ------------- | ------------- | 
|      id       |    integer    | primary key, unique  | 
|   username    |    string     | not null, unique  |
|     email     |    string     | not null, unique  | 
|hashedPassword |    binary     |   not null    |  

* `Users` has many `Reviews`
* `Users` has many `Items` through `Cart`
* `Users` has one `Cart`


***
## `Item`

|  column name  |   data type   |   details     | 
| ------------- | ------------- | ------------- | 
|      id       |    integer    | primary key, unique  | 
|  description  |    text       |   not null    |
|     price     |    decimal    |   not null    | 
|    rating     |    decimal    |   not null    |  
|   quantity    |    integer    |   not null    | 
|     url       |    string     |   not null    | 
|   favorite    |    boolean    |   default false  | 

* `Item` has many `Reviews`
* `Item` belongs to `inventory`

***
## `Inventory`

|  column name  |   data type   |   details     | 
| ------------- | ------------- | ------------- | 
|      id       |    integer    | primary key, unique  | 
|     name      |    string     | not null, unique  |
|     itemId    |    integer    | not null, foreign key  | 

* `Inventory` has many `Items`

***
## `Review`

|  column name  |   data type   |   details     | 
| ------------- | ------------- | ------------- | 
|      id       |    integer    | primary key, unique  | 
|    userId     |    string     | not null, foreign key |
|    itemId     |    string     | not null, foreign key | 
|    comment    |    binary     |   not null    |  
|  userRating   |    integer    |   not null    | 

* `Reviews` belongs to one `User`
* `Reviews` belongs to one `Item`

***
## `Cart`

|  column name  |   data type   |   details     | 
| ------------- | ------------- | ------------- | 
|      id       |    integer    | primary key, unique  | 
|    userId     |    string     | not null, foreign key  |
|    itemId     |    string     | not null, foreign key  | 
|    bought     |    binary     |  default false    | 
|  totalAmount  |    decimal    |        

* `Cart` has one `User`
* `Cart` has many `Items`

***
## `Cart`

|  column name  |   data type   |   details     | 
| ------------- | ------------- | ------------- | 
|      id       |    integer    | primary key, unique  | 
|     name      |    string     | not null |


 