# Database Schema

## **`users`**

| column name     | data type     | details               |
| --------------- | ------------- | --------------------- |
| id              | INT           | NOT NULL, PRIMARY KEY |
| username        | STRING(50)    | NOT NULL              |
| email           | STRING(255)   | NOT NULL, UNIQUE      |
| hashed_password | STRING.BINARY | NOT NULL              |
| createdAt       | DATETIME      | NOT NULL              |
| updatedAt       | DATETIME      | NOT NULL              |
