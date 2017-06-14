**Welcome to the book-voyage wiki!**

*Since the project is still small, all information is currently placed on this page.*

# Models/Database Implementation

![Database Diagram](https://edushifts.world/misc/book-voyage_github/book-voyage_database_20170614.png)

You can access the source of this picture at [QuickDBS](http://quickdatabasediagrams.com/), using the following code:
```
# Modify the code to update the DB schema diagram.
# To reset the sample schema, replace everything with
# two dots ('..' - without quotes).

Book
-
id PK id
title CharField(64)
authors id FK >-< Author.id
abstract CharField(512)
cover ImageField

Author
-
id PK id
first_name CharField
last_name CharField
date_of_birth DateField
bio TextField

BookInstance
-
id PK id
access_code CharField(64) IDENTITY
book id FK >- Book.id
#finalLat DecimalField # can be empty
#finalLon DecimalField # can be empty
batch id FK >- BookBatch.id
arrived boolean

BookOwning
-
id PK id
owner ForeignKey FK >- User.id
book_instance ForeignKey FK >- BookInstance.id
time DateField
message CharField(512)
location PointField()

BookBatch
-
id PK id
event CharField(64)
country CharField(64)
location Point()
date DateField

BookHolding
-
id PK id
holder ForeignKey FK >- User.id
book_instance ForeignKey FK >- BookInstance.id
#lat DecimalField
#lon DecimalField
time DateField
message CharField(512)
location PointField()

User # Django class
-
DJANGO CLASS
id PK id
username string
first_name string
last_name string
password string
email string

GROUPS # Django class
-
notifications boolean
anonymous boolean



[settings]
Position 155 35
Zoom 100
DefaultFieldType int
CaseSensitive on

[layout]
Book 193 134

BookInstance 447 171

User 808 281
Author -68 150
BookHolding 455 387
BookBatch -55 411
GROUPS 967 406
BookOwning 790 51
```