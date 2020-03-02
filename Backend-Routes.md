## HTML

* `GET /` `StaticPagesController#root`


## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `documents`
* `GET /api/chirps` - returns relevant documents (filtered by data/params)
* `GET /api/chirps/:id` - returns a document
* `POST /api/chirps` - create/upload a document
* `PATCH /api/chirps/:id` - update a document
* `DELETE /api/chirps/:id` - delete a document