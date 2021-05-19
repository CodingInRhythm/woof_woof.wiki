# Database Schema

## **`users`**

| column name     | data type     | details               |
| --------------- | ------------- | --------------------- |
| id              | INT           | NOT NULL, PRIMARY KEY |
| username        | STRING(50)    | NOT NULL, UNIQUE      |
| email           | STRING(255)   | NOT NULL, UNIQUE      |
| hashed_password | STRING.BINARY | NOT NULL              |
| createdAt       | DATETIME      | NOT NULL              |
| updatedAt       | DATETIME      | NOT NULL              |

////////////////////////////////////

TABLE users {
  id int [pk]
  email varchar
  userName varchar
  hashedPassword hashedPassword
  firstName varchar
  lastName varchar
  onlineStatus boolean
}

TABLE direct_messages {
  id int [pk]
  senderId int
  recipientId int
  message text
}

TABLE channels {
  id int [pk]
  name text
}

TABLE channels_users {
  id int [pk]
  userId int
  channelId int
}

TABLE channel_messages {
  id int [pk]
  userId int
  channelId int
  message text
}

TABLE groups {
  id int [pk]
  name text
}

TABLE groups_users {
  id int [pk]
  userId int
  groupId int
}

TABLE groups_messages {
  id int [pk]
  userId int
  groupId int
  message text
}



Ref: "direct_messages"."senderId" < "users"."id"

Ref: "direct_messages"."recipientId" < "users"."id"

Ref: "channels_users"."userId" < "users"."id"

Ref: "channels_users"."channelId" < "channels"."id"

Ref: "users"."id" < "channel_messages"."userId"

Ref: "groups_users"."userId" < "users"."id"

Ref: "channel_messages"."channelId" < "channels"."id"

Ref: "groups_users"."groupId" < "groups"."id"

Ref: "users"."id" < "groups_messages"."userId"

Ref: "groups_messages"."groupId" < "groups"."id"
