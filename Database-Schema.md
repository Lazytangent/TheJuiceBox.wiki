Schema for PostgreSQL using Sequelize ORM

![Schema Image](./JuiceBoxSchema-Pass4.png)

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`hashedPassword` | binary string | not null
`dateOfBirth` | date | not null

* Sequelize `belongsToMany` `Venues` through `CheckIns` association
* Sequelize `belongsToMany` `Drinks` through `DrinkReviews` association
* Sequelize `hasMany` `Drinks`

## `Drinks`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null
`description` | text | not null
`creatorId` | integer | not null, foreign key
`imageUrl` | string | nullable

* `creatorId` references `Users` table
* Sequelize `belongsTo` `User` association
* Sequelize `belongsToMany` `Users` through `DrinkReviews` association
* Sequelize `belongsToMany` `Venues` through `VenuesDrinks` association

## `DrinkReviews`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`drinkId` | integer | not null, foreign key
`review` | text | nullable
`isCreator` | boolean | not null
`liked` | boolean | not null, default=false
`stars` | integer | not null, default=0

* `userId` references `Users` table
* `drinkId` references `Drinks` table

## `Venues`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null
`location` | string | not null
`imageUrl` | string | nullable

* Sequelize `belongsToMany` `Users` through `CheckIns` association
* Sequelize `belongsToMany` `Drinks` through `VenuesDrinks` association

## `CheckIns`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`venueId` | integer | not null, foreign key
`timestamp` | timestamp | not null
`review` | text | nullable
`liked` | boolean | not null, default=false
`stars` | integer | not null, default=0

* `userId` references `Users` table
* `venueId` references `Venues` table

## `VenuesDrinks`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`venueId` | integer | not null, foreign key
`drinkId` | integer | not null, foreign key

* `venueId` references `Venues` table
* `drinkId` references `Drinks` table
