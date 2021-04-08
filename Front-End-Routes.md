# User-facing routes
## ```/login```
### Log in page
This page displays a log in form
+ ```GET /login```
+ ```POST /login```

## ```/signup```
### Sign up page
This page displays a signup form.
+ ```GET /signup```
+ ```POST /signup```

## ```/```
### Homepage
This page displays the ten most recent launched Products and their upvotes, as well as a navigation bar with login/signup or logout buttons and a search bar. Each Product has an update and delete button if it belongs to the currently logged-in user. Logged-in users can upvote the products on this page.
+ ```GET /```
+ ```POST /products/:id/upvotes```
+ ```DELETE /products/:id/upvotes```

## ```/users/:id```
### Profile Page
This page displays the user's identifying information that was collected during account creation, and allows logged in users to delete their profile
+ ```GET /users/:id```
+ ```DELETE /users/:id```


## ```/products```
### Product Creation Form
This page displays a form with which a logged-in user can craft a new Product, as well as a navigation bar with login/signup or logout buttons and a search bar.
+ ```GET /new-products```
+ ```POST /new-products```

## ```/products/:id```
### Product info page
This page displays an individual Product with associated comments and upvotes, as well as a navigation bar with login/signup or logout buttons and a search bar. If the logged-in user owns the Product, this page also displays an update and delete button. Logged in users can upvote the product and comments on this page, and can post comments. The logged-in owners of those comments can update or delete them.
+ ```GET /products/:id```
+ ```POST /products/:id/upvote```
+ ```DELETE /products/:id/upvote```

## ```/about-us```
### About
This page displays a small description of the team and a link to their respective professional contact pages.
+ ```GET /about-us```
+ ```GET /external-contact-link-here```