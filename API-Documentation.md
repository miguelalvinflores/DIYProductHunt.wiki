# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
## Comments
- A logged-in user may post, edit, and delete one of their own comments, removing it from the list of visible comments without causing a refresh/redirect. 
 
  + ```POST /api/comments/:id```
  + ```PUT /api/comments/:id```
  + ```DELETE /api/comments/:id```
## Upvotes
- A logged-in user can upvote a comment or product with visible confirmation without causing a refresh/redirect.

  + ```POST /api/products/:id/upvote```
  + ```DELETE /api/products/:id/upvote```
## Products
- A logged-in user can update or delete a product with visible confirmation without causing a refresh/redirect.

  + ```PUT /api/products/:id```
  + ```DELETE /api/products/:id```
## Profile
- A logged-in user can update their profile with visible confirmation without causing a refresh/redirect.

  + ```PUT /api/users/:id```
