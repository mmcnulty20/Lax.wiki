### users
| Column Name     | Data Type | Details                 |
|-----------------|-----------|-------------------------|
| id              | integer   | not null, primary key   |
| username        | string    | not null, index, unique |
| email           | string    | not null, index, unique |
| avatar_image    | string    | not null                |
| password_digest | string    | not null                |
| session_token   | string    | not null, index, unique |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |

### channels
| Column Name | Data Type | Details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| name        | string    | not null, index, unique |
| topic       | string    | not null                |
| admin_id    | integer   | not null, index         |
| is_private  | boolean   | not null                |
| created_at  | datetime  | not null                |
| updated_at  | datetime  | not null                |


### messages
| Column Name      | Data Type | Details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| body             | string    | not null              |
| messageable_id   | integer   | not null, index       |
| messageable_type | string    | not null              |
| author_id        | integer   | not null, index       |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |

### direct_messages
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

### memberships
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, index       |
| joinable_id   | integer   | not null, index       |
| joinable_type | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

   index on `[:joinable_id, :user_id], unique: true`

Things you can join being "channels", "direct messages", and possibly (if I get there) "workspaces"


## Possible Bonus features:
1. Add additional **threads** table as a messageable type for responses (note that slack only has one "parent" comment of a thread and does not nest)
   | Column Name | Data Type | Details               |
   |-------------|-----------|-----------------------|
   | id          | integer   | not null, primary key |
   | message_id  | integer   | not null, index       |
   | created_at  | datetime  | not null              |
   | updated_at  | datetime  | not null              |
2. Add online status to users table
3. Add **viewed_messages** table
   | Column Name | Data Type | Details                  |
   |-------------|-----------|--------------------------|
   | id          | integer   | not null, primary key    |
   | user_id     | integer   | not null, index          |
   | message_id  | integer   | not null, index          |
   | viewed      | boolean   | not null, default: false |
   | created_at  | datetime  | not null                 |
   | updated_at  | datetime  | not null                 |
4. Add **pins** table/functionality
   | Column Name | Data Type | Details               |
   |-------------|-----------|-----------------------|
   | id          | integer   | not null, primary key |
   | channel_id  | integer   | not null, index       |
   | message_id  | integer   | not null, index       |
   | created_at  | datetime  | not null              |
   | updated_at  | datetime  | not null              |
5. Add workspaces table/functionality (would also require an admin table so there could be multiple, possibly removing admin_id from channels, but adding workspace_id to channels instead. Also change channel name indexing to be indexed on `[:workspace_id, :name], unique: true`

   **workspaces**
   | Column Name    | Data Type | Details                 |
   |----------------|-----------|-------------------------|
   | id             | integer   | not null, primary key   |
   | workspace_name | string    | not null, index, unique |
   | display_name   | string    | not null                |
   | description    | string    |                         |
   | thumbnail      | string    |                         |
   | website        | string    |                         |
   | created_at     | datetime  | not null                |
   | updated_at     | datetime  | not null                |
   
   **admins**
   | Column Name    | Data Type | Details               |
   |----------------|-----------|-----------------------|
   | id             | integer   | not null, primary key |
   | user_id        | integer   | not null, index       |
   | adminable_id   | integer   | not null, index       |
   | adminable_type | string    | not null              |
   | created_at     | datetime  | not null              |
   | updated_at     | datetime  | not null              |

