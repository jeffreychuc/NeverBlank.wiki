**Routes**

## HTML
+ `GET /` `StaticPagesController#root`

## API Endpoints

### `notes`
+ `GET /api/notes/` - gets notes for current user
+ `GET /api/notes/:note_id` - gets specific note
+ `POST /api/notes/` - create note
+ `PATCH /api/notes/` - update note
+ `DELETE /api/notes/` - deletes note

### `notebooks`
+ `GET /api/notebooks/` - gets notebooks for current user
+ `GET /api/notebooks/:note_id` - gets specific notebook
+ `POST /api/notebooks/` - create notebook
+ `PATCH /api/notebooks/` - update notebook
+ `DELETE /api/notebooks/` - deletes notebook

### `tags`
+ `GET /api/tags/` - gets tags for current user
+ `GET /api/tags/:tag_id` - gets specific tag
+ `POST /api/tags/` - create tag
+ `PATCH /api/tags/` - update tag
+ `DELETE /api/tags/` - deletes tag



### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

## Frontend Routes
+ `/login/`
+ `/signup/`
+ `/notes/:note_id`
+ `/notes/new`
+ `/notebooks`
+ `/notebooks/new`
+ `/notebooks/:notebook_id`
+ `/notebooks/:notebook_id/:note_id`
+ `/tags`
+ `/tags/new`
+ `/tags/:tag_id`
+ `/tags/:tag_id/:note_id`
