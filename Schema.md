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
| author_id    | integer   | not null, foreign key |
| date         | date      | not null              |
| note         | text      |                       |
| group_id     | integer   |                       |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* equal, inclusion: {in: ["true", "false"] }
* author_id references current user
* group_id references group

## **`Friends`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| friend_id   | integer   | not null              |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not_null              |
| updated_at  | datetime  | not_null              |

* user_id references user who have this friend

## **`Groups`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| update_at   | datetime  | not_null              |
| create_at   | datetime  | not_null              |


## **`Members`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| member_id   | integer   | not null              |
| group_id    | integer   | not null              |
| update_at   | datetime  | not_null              |
| create_at   | datetime  | not_null              |

* member_id references member of group
* group_id references group

## **`Split`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| payer_id    | integer   | not_null, foreign key |
| bill_id     | integer   | not_null, foreign key |
| amount      | float     | not null              |
| update_at   | datetime  | not_null              |
| create_at   | datetime  | not_null              |

* payer_id references users gonna pay for this bill
* bill_id references bill to be paid