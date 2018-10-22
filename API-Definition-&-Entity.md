## Verification
```
type Verification {
  id: Int!
  target: String!       // Email         or Phone
  payload: String!      // xxx@gmail.com or +1333212323
  key: String!          // url link      or 3456 
  verified: Boolean!
  createdAt: String!
  updatedAt: String
}
```
**Entity**: [Verification](https://github.com/junlee91/uber/blob/master/src/entities/Verification.ts)

### Creating Key
```
@BeforeInsert()
  createKey(): void {
    if (this.target === PHONE) {
      this.key = Math.floor(Math.random() * 100000).toString();
    } else if (this.target === EMAIL) {
      this.key = Math.random()
        .toString(36)
        .substr(2);
    }
  }
```

## Message
```
type Message {
  id: Int!
  text: String!
  chat: Chat!
  user: User!
  createdAt: String!
  updatedAt: String
}
```
## Chat
```
type Chat {
  id: Int!
  messages: [Message]!
  participants: [User]!
  createdAt: String!
  updatedAt: String
}
```