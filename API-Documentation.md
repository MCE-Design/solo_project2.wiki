# User
## Create one user
`POST /users`
## Read one user (on login)
`GET /users`
## Update one user (profile)
`PUT /users/:id`
## Delete
`DELETE /users/:id`

# Business Page
## Read one business
`GET /business/:id`
## Read all reviews for a business
`GET /business/:id/review`

# Photos
## Read all photos for a business
`GET /business/:id/photos`
## Post a photo for a business
`POST /business/:id/photos`
## Edit photo caption
`PUT /photos/:id`
## Delete a photo
`DELETE /photos/:id`

# Review
## Create a review
`POST /review/:id`
## Read one review
`GET /review/:id`
## Update a review
`PUT /review/:id`
## Delete a review
`DELETE /review/:id`

# Search 
## Read businesses
`GET /business/:id`

# Map (may or may not depending on difficulty of the API)
## Read
`GET /business/:id`