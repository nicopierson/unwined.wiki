# Database Schema

## Users 👤 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| username | string | NOT NULL | |
| email | string | NOT NULL, UNIQUE | |
| hashedPassword | string | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### Sequelize Associations
- belongsTo `Wineries`
- hasMany `Wines`
- hasMany `Reviews`

## Wines 🍷 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| name | varchar | NOT NULL | |
| imageUrl | varchar | NOT NULL | |
| description | text | NULL | |
| origin | varchar | NOT NULL | |
| userId | integer | NOT NULL | FK |
| wineryId | integer | NOT NULL | FK |
| colorTypeId | integer | NOT NULL | FK |
| wineTypeId | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### Sequelize Associations
- belongsTo `Users`
- belongsTo `Wineries`
- hasMany `Reviews`
- belongsTo `ColorType`
- belongsTo `WineType`

## Wineries 🏪 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| name | string | NOT NULL, UNIQUE | |
| ownerId | string | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### Sequelize Associations
- belongsTo `Users`
- hasMany `Reviews`

## Reviews ✅ 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| comments | text | NULL | |
| userId | integer | NOT NULL | FK |
| wineId | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### Sequelize Associations
- hasMany `Users`
- hasMany `Wines`

## WineTypes 🍇 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| type | varchar | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### Sequelize Associations
- hasMany `Wines`

## ColorTypes
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| color | varchar | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### Sequelize Associations
- hasMany `Wines`