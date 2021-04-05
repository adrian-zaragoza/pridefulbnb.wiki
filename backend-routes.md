# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `session`
* `POST /api/session` for log in
* `DELETE /api/session` for log out

### `places`
* `GET /api/places`
* `GET /api/places/:id`
* `POST /api/places`
* `PATCH /api/places/:id`
* `DELETE /api/places/:id`

### `users`
* `POST /api/users`

### `bookings`
* `GET /api/bookings/:id`
* `POST /api/bookings/:id`

### `reviews`
* `GET /api/places_id/reviews`
* `POST /api/places_id/reviews`
