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
- belongsTo `Stores`
- hasMany `Wines`
- hasMany `CheckIns`

## Wines 🍷 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| name | varchar | NOT NULL | |
| imageUrl | varchar | NOT NULL | |
| description | text | NULL | |
| userId | integer | NOT NULL | FK |
| storeId | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### Sequelize Associations
- belongsTo `Users`
- belongsTo `Stores`
- hasMany `CheckIns`

## Stores 🏪 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| name | string | NOT NULL, UNIQUE | |
| ownerId | string | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### Sequelize Associations
- belongsTo `Users`
- belongsTo `Stores`
- hasMany `CheckIns`

## CheckIns ✅ 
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