## **`User`**

| Column Name       | Data Type | Details  |
|-------------------|-----------|----------|
| `id`              | number    | required |
| `username`        | string    | required |
| `email`           | string    | required |
| `hashedPassword`  | string    | required |
| `bio`             | string    | optional |
| `profileImageUrl` | datetime  | required |
| `Likes`           | datetime  | optional |
| `created_at`      | datetime  | required |
| `updated_at`      | datetime  | required |



## **`Itinerary`**

| Column Name       | Data Type              | Details     |
|-------------------|------------------------|-------------|
| `author`          | Schema.Types.ObjectId  | ref: user   |
| `title`           | string                 | required    | 
| `description`     | string                 | optional    |
| `country`         | string                 | required    |
| `imageUrls`       | string                 | optional    |
| `likes`           | number                 | default: 0  |
* `has_many: events`
* `has_many: transportations`
* `has_many: livings`



## **`Transportation`**

| Column Name            | Data Type |
|------------------------|-----------|
| `transportationTitle`  | string    | 
| `startLocation`        | string    |
| `endLocation`          | string    |
| `startTime`            | string    |
| `endTime`              | string    |
| `startDate`            | date      |
| `endDate`              | date      |
| `description`          | string    |
| `cost`                 | number    |



## **`Living`**

| Column Name            | Data Type |
|------------------------|-----------|
| `livingTitle`          | string    | 
| `startTime`            | string    |
| `endTime`              | string    |
| `startDate`            | date      |
| `endDate`              | date      |
| `location`             | string    |
| `description`          | string    |
| `cost`                 | number    |



## **`Like`**

| Column Name     | Data Type               | Details                   |
|-----------------|-------------------------|---------------------------|
| `user`          | Schema.Types.ObjectId   | ref: User                 |
| `itinerary`     | Schema.Types.ObjectId   | ref: Itinerary            |



## **`Event`**

| Column Name            | Data Type |
|------------------------|-----------|
| `eventTitle`           | string    | 
| `startTime`            | string    |
| `endTime`              | string    |
| `date`                 | date      |
| `location`             | string    |
| `description`          | string    |
| `category`             | string    |
| `cost`                 | number    |