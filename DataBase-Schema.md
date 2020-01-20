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
`password_digest` | string | required
`session_token` | string | required, unique
`date` | date | default Date.now
