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
| venue | string(255) | not null, FK(Users) |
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
| name | string(50) | not null, unique|
| type | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* Categories belongsTo Events

# Location
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | integer| not null, FK(Trails)|
| address | integer | not null, FK(Users)|
| createdAt | date | not null |
| updatedAt | date | not null |

* Location belongsTo Events