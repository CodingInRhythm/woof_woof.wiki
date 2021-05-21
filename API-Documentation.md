# API Routes

## session
- `GET /user/id:`
- `GET /api/session/`

## channels
- A logged in user can create channels, delete channel, 
  - `GET /channels/userId:`
  - `POST /channels/`
  - `DELETE /channels/id:`

## messages
- A logged in user can send, delete, edit messages without causing a refresh/redirect.
  - `GET /messages/channels/channel_id:`
  - `GET /messages/dm/recipient_id:`
  - `POST /messages/channels/channel_id:`
  - `POST /messages/dm/recipient_id:`
  - `PUT /messages/channels/message_id:`
  - `PUT /messages/dm/message_id:`
  - `DELETE /messages/channels/message_id:`
  - `DELETE /messages/dm/message_id:`

