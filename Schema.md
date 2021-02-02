# Postgres Database Schema
## `users`
|Column Name|Data Type   |Details   |
|---|---|---|
|  `id` |  integer |  not null, primary key |
| `username`  | string  |  not null, indexed, unique |
|  `email` |  string |  not null, indexed, unique |
|  `password_digest` | string  |  not null |
| `session_token`  |  string |  not null, indexed, unique |
|  `created_at` | datetime  |  not null |
| `updated_at`  |  datetime |  not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `friends`
|Column Name|Data Type   |Details   |
|---|---|---|
|  `id` |  integer |  not null, primary key |
| `user_id`  | integer|  not null, indexed, foreign key |
| `friend_id`  | integer|  not null, indexed, foreign key |
|  `created_at` | datetime  |  not null |
| `updated_at`  |  datetime |  not null |

* `user_id` references `users`
* `friend_id` references `users`
* index on `user_id`
* index on `friend_id`

## `posts`
|Column Name|Data Type   |Details   |
|---|---|---|
|  `id` |  integer |  not null, primary key |
| `poster_id`  | integer|  not null, indexed, foreign key |
|  `body` |  string |  not null |
|  `created_at` | datetime  |  not null |
| `updated_at`  |  datetime |  not null |

* `poster_id` references `users`
* index on `poster_id`

## `comments`
|Column Name|Data Type   |Details   |
|---|---|---|
|  `id` |  integer |  not null, primary key |
| `commenter_id`  | integer|  not null, indexed, foreign key |
| `post_id`  | integer|  not null, indexed, foreign key |
|  `body` |  string |  not null |
|  `created_at` | datetime  |  not null |
| `updated_at`  |  datetime |  not null |

* `commenter_id` references `users`
* `post_id` references `posts`
* index on `commenter_id`
* index on `post_id`