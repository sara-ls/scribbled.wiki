## HTML

* `GET /` `StaticPagesController#root`


## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `documents`
* `GET /api/docs` - returns relevant documents (filtered by data/params)
* `GET /api/docs/:id` - returns a document
* `POST /api/docs` - create/upload a document
* `PATCH /api/docs/:id` - update a document
* `DELETE /api/docs/:id` - delete a document