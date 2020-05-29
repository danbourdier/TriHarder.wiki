# Frontend Routes
Below is our component hierarchy
* `Root`
  * `App`
    * `NavBar`(tabs, profile, ad 
      * Main component(s) outlined under `nested_routes`
    * `Footer`

The following nested routes under App will render our Presentational Components

* `/`
  * `splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/home_page`
  * `/dashboard`
    * `RouteIndex`
      * `RouteIndexItem`
        * `CommentIndex`
          * `CommentIndexItem`
  * `/activity_feed`
    * `CommentIndex`
      * `CommentIndexItem`
  * `/stats`
    * `statsIndex`
      * `statsIndexItem`

* `/route/new`
  * `RouteForm`

* `/friends`
  * `FriendIndex`
    * `FriendIndexItem`

* `/searchFriends`
  * `FriendSearchForm`