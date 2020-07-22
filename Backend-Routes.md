**HTML**
* GET/ StaticPagesController#root

***

**API Endpoints**
> USERS
* GET/api/users/:user_id - returns the user's profile page
* POST/api/users - registers a user

> SESSION
* POST/api/session - login a user
* DELETE/api/session - logout a user

> PRODUCTS
* GET/api/products - returns all products 
* GET/api/products/:product_id - returns a particular product
* POST/api/products - creates a new product
* PATCH/api/products/:product_id - edits a particular product
* DELETE/api/products/:product_id - deletes a particular product

> SHOPPING CART
* GET/api/users/:user_id/items - returns all items in user's cart
* POST/api/users/:user_id/items - adds an item to a user's cart
* PATCH/api/users/:user_id/items/:product_id - edits an item in cart
* DELETE/api/users/:user_id/items/:product_id - removes an item in cart

> REVIEWS
* GET/api/products/:product_id/reviews - returns all reviews of a product
* POST/api/products/:product_id/reviews - creates a review
* PATCH/api/products/:product_id/reviews/:review_id - edits a review
* DELETE/api/products/:product_id/reviews/:review_id - removes a review
