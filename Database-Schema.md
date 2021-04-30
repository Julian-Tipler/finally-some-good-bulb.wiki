# Users
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not null                  |
| email           | string    | not null, indexed, unique |
| password        | string    | not null                  |
| first_name      | string    | not null                  |
| last_name       | string    | not null,                 |

# Bulbs
| column name | data type |      details      |
|:-----------:|:---------:|:-----------------:|
| id          | integer   | not null          |
| user_id     | string    | not null, indexed |
| brightness  | integer   | not null          |
| color       | integer   | not null          |

# Groups

| column name | data type |      details      |
|:-----------:|:---------:|:-----------------:|
| id          | integer   | not null          |
| user_id     | string    | not null, indexed |
| bulb_ids    | integer   | not null          |
| brightness  | integer   | not null          |
| color       | integer   | not null          |

