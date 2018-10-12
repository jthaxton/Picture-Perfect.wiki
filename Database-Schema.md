`users`

column name | data type | details
------------|-----------|-
```id```          | integer   | not null, primary key
```username```    | string    | not null, indexed, unique
```session_token```| string    | not null, indexed, unique
```password_digest``` | string | not null
```email```        | string    | not null, unique, indexed

* index on `username, unique: true`
* index on `session_token, unique: true`
* `has_many :pictures`
* `has_many :follows`
* `has_many :followers`
* `has_many :affection`


`pictures`

column name | data type | details
------------|-----------|-
```id```          | integer   | not null, primary key
```user_id ```    | integer   | not null, indexed, foreign key
```body```        | text      | 

* index on `user_id`
* `belongs_to :user`


`follows`

column name | data type | details
------------|-----------|-
```id```          | integer    | not null, primary key
```follower_id```     | integer   | not null, indexed, foreign key
```followee_id```     | integer   | not null, indexed, foreign key

* index on `follower_id`
* index on `followee_id`
* `belongs_to :user`