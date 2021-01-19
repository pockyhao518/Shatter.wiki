## **`Users`**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| created_at	  | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username

## **`Bills`**
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| amount       | float     | not null              |
| equal        | bollean   | not null              |
| description  | string    | not null              |
| owner_id     | integer   | not null, foreign key |
| date         | date      | not null              |
| note         | text      |                       |
| group_id     | integer   | foreign key           |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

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

## **`Groups`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| creater_id  | integer   | not null, foreign key |
| update_at   | datetime  | not_null              |
| create_at   | datetime  | not_null              |

* creater_id references users

## **`Friend_Paid`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| friend_id   | integer   | not null, foreign key |
| bill_id     | integer   | not_null, foreign key |
| update_at   | datetime  | not_null              |
| create_at   | datetime  | not_null              |
| amount      | float     | not null              |

* friend_id references friends
* bill_id references bills