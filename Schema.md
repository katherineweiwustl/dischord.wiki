Welcome to the dischord wiki!

## `servers`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | int       | not null, primary key         | 
| `name`            | string    | not null                      |   
| `owner_id`        | integer   | not null, foreign key, indexed|   
| `members`         | array     | not null                      |

+ `owner_id` references a user from the user db
+ index on `owner_id, unique: true`
+ foreign key in the channels and text DBs, same w messages
+ we don't want to store messages in the server DB, we want a different messages table (messages foreign key is in the channel ID)