# USERS
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| email | string | not null, unique |
| username | string | not null |
| hashed_password | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* Users have many Campaigns
* Email is unique for every user

# CAMPAIGNS
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| title | string | not null |
| description | string |not null |
| user_id | integer | not null, foreign key |
| created_at | timestamp | not null |

* Campaigns belong to one User
* Campaigns have many Tags

# CATEGORIES
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| name | string | not null |
| description | string |not null |

* Categories have many Tags

# TAGS
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| name | string | not null |
| description | string |not null |
| campaign_id | integer | not null, foreign key |
| category_id | integer | foreign key |
| created_at | timestamp | not null |

* Tags belong to a Campaign
* Tags belong to a Category
* Tags belong to many Notes through the Notes_Tags table
* Tags can have one Stat_Block they are associated to

# NOTES
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| content | string |not null |
| created_at | timestamp | not null |

* Notes belong to many Tags through the Notes_Tags table

# NOTES_TAGS
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| note_id | integer |not null |
| tag_id | integer |not null |

* A through table representing the many-to-many relationship between Notes and Tags

# STAT_BLOCK (stretch goal)
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| ac | integer |  |
| max_hp | integer | |
| dex_mod | integer | |
| pp | integer | |
| tag_id | integer | not null, foreign key |

* Stat_Blocks have one Tag they are associated to