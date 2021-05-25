# Postgres Database Schema

## `users`
| **column name**    | **data type** | **details**               |
|--------------------|---------------|---------------------------|
| `id`               | integer       | not null, primary key     |
| `email`            | string        | not null, indexed, unique |
| `password_digest`  | string        | not null                  |
| `session_token`    | string        | not null, indexed, unique |
| `first_name`       | string        | not null                  |
| `last_name`        | string        | not null                  |
| `birth_date`       | date          | not null                  |
| `current_location` | string        | not null                  |
| `phone_number`     | string        | not null                  |
| `gender`           | string        | not null                  |
| `identity`         | string        | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on `email`, unique: true
* index on `session_token`, unique: true

## `places`
| **column name**       | **data type** | **details**                    |
|-----------------------|---------------|--------------------------------|
| `id`                  | integer       | not null, primary key          |
| `title`               | string        | not null                       |
| `location`            | string        | not null, indexed              |
| `type_of_place`       | string        | not null                       |
| `max_guests`          | integer       | not null                       |
| `num_of_bedrooms`     | integer       | not null                       |
| `num_of_bathrooms`    | integer       | not null                       |
| `num_of_beds`         | integer       | not null                       |
| `about`               | text          | not null                       |
| `nearby_attractions`  | text          |                                |
| `rules`               | text          |                                |
| `price_per_day`       | integer       | not null                       |
| `cancellation_policy` | text          | not null                       |
| `check_in_from`       | string        | not null                       |
| `check_out_before`    | string        | not null                       |
| `owner_id`            | integer       | not null, indexed, foreign key |
| `created_at`          | datetime      | not null                       |
| `updated_at`          | datetime      | not null                       |

* `owner_id` references `users`
* index on `owner_id`
* index on `location`

## `bookings`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `traveler_id`   | integer       | not null, indexed, foreign key |
| `place_id`      | integer       | not null, indexed, foreign key |
| `start_stay`    | date          | not null                       |
| `end_stay`      | date          | not null                       |
| `num_guests`    | integer       | not null                       |
| `total`         | integer       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `traveler_id` references `users`
* `place_id` references `places`
* index on `traveler_id`
* index on `place_id`

## `reviews`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `body`          | text          | not null                       |
| `author_id`     | integer       | not null, indexed, foreign key |
| `place_id`      | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `author_id` references `users`
* `place_id` references `places`
* index on `author_id`
* index on `place_id`
