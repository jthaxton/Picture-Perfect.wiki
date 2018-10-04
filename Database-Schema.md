Welcome to the Fullstack wiki!


```
users
```
column name | data type | details
------------|-----------|-
```id```          | integer   | not null, primary key
```username```    | string    | not null, indexed, unique
```session_token```| string    | not null, indexed, unique
```password_digest``` | string | not null
```email```        | string    | not null, unique, indexed

```has_many :pictures```
```has_many :follows```
```has_many :followers```
```has_many :affection```

```
pictures
```
column name | data type | details
------------|-----------|-
```id```          | integer   | not null, primary key
```user_id ```    | integer   | not null, indexed, foreign key

```belongs_to :user```

```
follows
```
column name | data type | details
------------|-----------|-
```id```          | integer    | not null, primary key
```user_id```     | integer   | not null, indexed, foreign key

```belongs_to :user```
