# Database Schema
## `users`
**column name** | **data type** | **details**
--- | --- | ---
`id` | string | required
`username` | string | required, unique
`email` | string | required
`fname` | string | required
`lname` | string | required
`children` | array |
`custom meals` | array |
`password_digest` | string | required
`session_token` | string | required, unique
`date` | date | default Date.now

## `children`
**column name** | **data type** | **details**
--- | --- | ---
`id` | string | required
`fname` | string | required
`selected meals` | array |
`tag_ids` <- preferences| array |
`favorites` | array |
`date` | date | default Date.now

## `meals` same as custom meals except all pre-seeded meals are added with an admin user_id
**column name** | **data type** | **details**
--- | --- | ---
`id` | string | required
`title` | string | required
`tag_ids` | array | required
`ingredients` | array | 
`instructions` | array |
`photoUrl` | string | required
`date` | date | default Date.now

## `selected` joins table
**column name** | **data type** | **details**
--- | --- | ---
`id` | string | required
`child_id` | number | required
`meal_id` | number | required
`date` | date | default Date.now

## `favorites` joins table
**column name** | **data type** | **details**
--- | --- | ---
`id` | string | required
`child_id` | number | required
`meal_id` | number | required
`date` | date | default Date.now

## `tags` 
**column name** | **data type** | **details**
--- | --- | ---
`id` | string | required
`title` | string | required
