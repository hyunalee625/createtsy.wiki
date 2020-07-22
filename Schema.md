**USERS**
Column_name | Type | Constraints
---| ---| ---|
id | integer | not null, primary key
email | string | not null, indexed, unique
first_name | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null


**PRODUCTS**
Column_name | Type | Constraints
---| ---| ---|
id | integer | not null, primary key
name | string | not null, indexed, unique
description | text | not null
price | integer | not null
seller_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null


**SHOPPING CART**
Column_name | Type | Constraints
---| ---| ---|
id | integer | not null, primary key
quantity | integer | not null
buyer_id | integer | not null, indexed, foreign key
product_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null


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

