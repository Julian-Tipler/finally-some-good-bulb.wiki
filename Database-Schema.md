# Users
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| email           | string    | not null, indexed, unique |
| password        | string    | not null                  |
| username        | string    | not null                  |

# Bulbs
| column name | data type |      details      |
|:-----------:|:---------:|:-----------------:|
| id          | integer   | not null          |
| user_ids    | string    | not null, indexed |
| name        | string    | not null          |
| brightness  | integer   | not null          |
| color       | integer   | not null          |
| flux        | integer   | not null, limit(1-6)|
| schedule    | object    | not null          | 

# Groups
| column name | data type |      details      |
|:-----------:|:---------:|:-----------------:|
| id          | integer   | not null          |
| user_id     | string    | not null, indexed |
| name        | string    | not null          |
| bulb_ids    | integer   | not null          |
| brightness  | integer   | not null          |
| color       | integer   | not null          |
| flux        | integer   | not null, limit(1-6)|
| schedule    | object    | not null          | 

# Activities (bonus feature)
| column name | data type |      details      |
|:-----------:|:---------:|:-----------------:|
| id          | integer   | not null          |
| user_id     | string    | not null, indexed |
| name        | integer   | not null          |
| bulb_ids    | integer   | not null          |
| brightness  | integer   | not null          |
| color       | integer   | not null          |
| flux        | integer   | not null, limit(1-6)|
| time limit  | string    | not null          |

//Group change overrides Bulb
