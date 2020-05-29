Backend Routes

# HTML
`GET /` `StaticPagesController#root`

# User
`POST /api/users`-signup page!
`GET /api/users/:user_id`-show page
`PATCH /api/users/:user_id`-update user info page

# Session
`POST /api/session`-login
`DELETE /api/session`-logout

# Route
`GET /api/routes`-route index at user page
`PATCH /api/routes/:route_id`-update route info
`POST /api/routes`-shows route
`DELETE /api/routes/:route_id`-destroy route
`GET /api/routes/:route_id`-show route info
