# users
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| firstName | string | not null |
| lastName | string | not null |
| email  | varchar  | not null, indexed, unique  |
| username  | varchar | not null, indexed, unique |
| hashedPassword  | varchar | not null |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |

* index on `email, unique: true`
* index on `username, unique: true`

# events
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| hostId | integer | not null, indexed, foreign key |
| venueId  | integer | not null, indexed, foreign key|
| categoryId  | integer | not null, indexed, foreign key|
| name  | varchar | not null, unique |
| date  | date | not null |
|start_time | time | not null |
|end_time | time | not null |
| description  | text | not null |
| created_at  | datetime | not null |
| updated_at  | datetime | not null |

* index on `name, unique: true`
* index on `hostId`
* index on `venueId`
* index on `categoryId`
* `hostId` references `users`
* `venueId` references `venues`
* `categoryId` references `categories`

# registrations
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| eventId | integer | not null, indexed, foreign key |
| userId | integer | not null, indexed| 
| created_at | datetime | not null |
| updated_at  | datetime | not null |

* index on `eventId`
* index on `userId`
* `id` references `users`
* `eventId` references `events`

# venues
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| name | string | not null, indexed, unique| 
| address | varchar | not null| 
| city | string | not null| 
| state | string | not null| 
| zipCode | integer | not null| 
| created_at | datetime | not null |
| updated_at  | datetime | not null |

* `id` references `categories`
* index on `name, unique: true`

# categories
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| category | varchar | not null, indexed, unique| 
| created_at | datetime | not null |
| updated_at  | datetime | not null |

* index on `category, unique: true`