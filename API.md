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