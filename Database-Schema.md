## `users`
| **Column Name**   | **Data Type** | **Details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `zip_code`        | integer       | not null                  |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

## `reviews`
| **Column Name** |  **Data Type** | **Details                      |
|-----------------|----------------|--------------------------------|
| `id`            | integer        | not null, primary key          |
| `rating`        | integer        | not null                       |
| `comment`       | text           | not null                       |
| `user_id`       | integer        | not null, indexed, foreign key |
| `business_id`   | integer        | not null, indexed, foreign key |
| `created_at`    | datetime       | not null                       |
| `updated_at`    | datetime       | not null                       |
+ `user_id` is an association to the users table
+ `business_id` is an association to the business table


## `businesses`
| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null, indexed     |
| `phone_num`     | string        | not null              |
| `time_open`     | datetime      | not null              |
| `time_close`    | datetime      | not null              |
| `website`       | string        |                       |
| `cost`          | string        | not null              |
| `address`       | string        | not null, unique      |
| `city`          | string        | not null              |
| `state`         | string        | not null              |
| `zip`           | integer       | not null              |
| `longitude`     | float         | not null              |
| `latitude`      | float         | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `categories`
| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null, unique      |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `business_categories`
| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `category_id`   | integer       | not null, indexed, foreign key |
| `business_id`   | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
+ `category_id` is an association to the category table
+ `business_id` is an association to the business table