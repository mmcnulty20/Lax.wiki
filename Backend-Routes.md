## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### users 
* `GET /api/users/`
     - returns all usernames/avatar_images (for auto-fill/suggestions when searching by username)
* `GET /api/channels/:channel_id/users`
    - returns all users belonging to current channel
* `GET /api/dms/:dm_id/users`
    - returns all users belonging to a dm (current_user must have membership to dm)
* `GET /api/users/:user_id`
    - returns profile information about the user (for now just username and image_url)
* `POST /api/users`
    - sign up for a new account
* `PATCH /api/users/:id`
    - edit account details (only for current_user, can edit username, email, password, avatar_img)
* `DELETE /api/users/:id`
    - delete current_user's account

### session
* `POST /api/session`
    - sign in
* `DELETE /api/session`
    - sign out

### channels
* `GET /api/channels`
    - returns all channels (for auto-fill/suggestions when searching for channels)
* `GET /api/users/:user_id/channels`
    - returns all channels the current_user is a member of
* `GET /api/channels/:id`
    - returns a channel
* `POST /api/channels`
    - create a new channel
* `PATCH /api/channels/:id`
    - edit a channel (can edit name and topic, or make a public channel private)
* `DELETE /api/channels/:id`
    - delete a channel (requires current_user to match admin_id)

### messages
* `GET /api/channels/:channel_id/messages`
    - returns all messages for a channel
* `GET /api/dms/:dm_id/messages`
    - returns all messages for a direct_message
* `GET /api/message/:id`
    - return a single message (I don't know if this would be useful outside of the bonus pin functionality)
* `POST /api/channels/:channel_id/messages`
    - submits new message for a channel
* `POST /api/dms/:dm_id/messages`
    - submits message for a direct_message
* `PATCH /api/message/:id`
    - edits a message's body

I'd like to add delete functionality, but it technically doesn't exist in Slack

### direct_messages
* `GET /api/dms`
    - returns all direct_messages for the current_user
* `GET /api/dms/:id` 
    - returns one direct_messages (current_user must be a member)
* `POST /api/dms`
    - create a new direct_message

### memberships
* `POST /api/channels/:channel_id/memberships`
     - adds the user as a member of the current channel
* `DELETE /api/channels/:channel_id/memberships`
    - removes user membership of a channel  
* `DELETE /api/dms/:dm_id/memberships`
    - removes membership to direct_message for the current_user

Note: You cannot add additional memberships to a direct_message after it has posted
