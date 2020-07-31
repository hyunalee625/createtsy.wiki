**USERS**
Column_name | Type | Constraints
---| ---| ---|
id | integer | not null, primary key
email | string | not null, indexed, unique
first_name | string | not null
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

* index on `email, unique: true`
* index on `session_token, unique: true`

**PRODUCTS**
Column_name | Type | Constraints
---| ---| ---|
id | integer | not null, primary key
product_name | string | not null, indexed, unique
description | text | not null
price | integer | not null
created_at | datetime | not null
updated_at | datetime | not null

* index on `name, unique: true`

**SHOPPING CART**
Column_name | Type | Constraints
---| ---| ---|
id | integer | not null, primary key
quantity | integer | not null
buyer_id | integer | not null, indexed, foreign key
product_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* `buyer_id` references `users`
* `product_id` references `products`
* index on `buyer_id, product_id`

**REVIEWS**
Column_name | Type | Constraints
---| ---| ---|
id | integer | not null, primary key
body | text | not null
rating | integer | not null
author_id | integer | not null, indexed, foreign key
product_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* index on `author_id, product_id`
* `author_id` references `users`
* `product_id` references `products`

