# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| userName | string(50) | not null, unique |
| email | string(255) | not null, unique |
| hashedPassword |    | not null |
| createdAt |  date  | not null |
| updatedAt |  date  | not null |

* User hasMany Tickets
* User hasMany Events

# events
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| hostId | string(255) | not null, unique|
| venueId | string(255) | not null, FK(Users) |
| categoryId | int | not null |
| name | varchar | not null |
| date | datetime | not null |
| capacity | int | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* Events belongsTo User
* Events hasMany Tickets
* Events hasMany Categories
* Events hasMany Location

# Tickets 
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| eventId | integer| not null, FK(Trails)|
| userId | integer | not null, FK(TrailList) |
| createdAt | date | not null |
| updatedAt | date | not null |

* Tickets belongsTo User
* Tickets belongTo Events

# Categories
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| type | varchar | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* Categories belongsTo Events

<img width="433" alt="Screen Shot 2021-07-18 at 8 53 38 PM" src="https://user-images.githubusercontent.com/42120659/126088223-559485d7-d174-410c-8ce9-91702d04eaa8.png">

