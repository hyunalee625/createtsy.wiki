* `ROOT`
  * `App`
    * `NavBar`
      * Logo
      * Search bar
      * Login button
      * Shopping cart
      * Logo
    * `Main Component`
    * `Footer`
***
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
***

* `/`
  * `Splash`

* `/login`
  * `SessionForm`

* `/register`
  * `SessionForm`

* `/users/:user_id`
  * `ProfileComponent`

* `/products`
  * `ProductIndex`

* `/products/:product_id`
  * `ProductComponent`

* `/items/:item_id`
  * `ItemShow`

* `/reviews/:review_id`
  * `ReviewShow`

* `/reviews/:review_id/edit`
  * `ReviewForm`

* `/reviews/new`
  * `ReviewForm`




