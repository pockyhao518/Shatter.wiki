## **`Users`**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at	  | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username

## **`Bills`**
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| amount       | float     | not null              |
| equal        | bollean   | not null              |
| description  | string    |                       |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
| owner_id     | integer   | not null, foreign key |
| split_number | integer   | not null              |
| group_id     | integer   | foreign key           |

* equal, inclusion: {in: ["true", "false"] }
* owner_id references users
* group_id references groups

## **`Friends`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| bill_id     | integer   |                       |
| leader_id   | integer   | not null, foreign key |
| created_at  | datetime  | not_null              |
| updated_at  | datetime  | not_null              |
| group_id    | integer   |                       |

* bill_id references bills
* leader_id references users
* group_id references group