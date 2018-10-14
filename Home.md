# Development Note

This is a development note for this project. All files and packages I used will be documented in here with short descriptions. Follow the links for more information. 

### Configuration and linting for TS files 
* [`tsconfig.json`](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html)
* [`tslint.json`](https://github.com/Microsoft/TypeScript/blob/master/tslint.json)

### Type definitions for TS
DefinitelyTyped is the most popular repository of Declaration Files for many many JavaScript libraries most of which do not provide their own declaration files (as they are not developed with TypeScript and are not committed to work with it). 
* [Stack overflow "What is DefinitelyTyped?"](https://stackoverflow.com/a/39907679) 
* [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)

### GraphQL-Yoga
[`graphql-yoga`](https://github.com/prismagraphql/graphql-yoga) is similar to [`create-react-app`](https://github.com/facebook/create-react-app) for graphql projects and based on the following libraries & tools:

* [`express`](https://github.com/expressjs/express)/[`apollo-server`](https://github.com/apollographql/apollo-server): Performant, extensible web server framework
* [`graphql-subscriptions`](https://github.com/apollographql/graphql-subscriptions)/[`subscriptions-transport-ws`](https://github.com/apollographql/subscriptions-transport-ws): GraphQL subscriptions server
* [`graphql.js`](https://github.com/graphql/graphql-js)/[`graphql-tools`](https://github.com/apollographql/graphql-tools): GraphQL engine & schema helpers
* [`graphql-playground`](https://github.com/graphcool/graphql-playground): Interactive GraphQL IDE

### Middleware
Ways the app handles requests
* [helmet](https://github.com/helmetjs/helmet) - Help secure Express apps with various HTTP headers
* [cors](https://www.npmjs.com/package/cors) - Accept connections from other clients
* [morgan](https://github.com/expressjs/morgan) - HTTP request logger middleware for node.js

Registering middlewares in graphql-yoga
```
private middlewares = (): void => {
  this.app.express.use(cors());
  this.app.express.use(logger("dev"));
  this.app.express.use(helmet());
};
```


## Resolvers
### Public Resolvers:
- [x] Sign In / Sign Up with Facebook
- [x] Sign In with Email
- [x] Start Phone number verification
- [x] Complete phone number verification
- [x] Sign up with Email 
---
### Private Resolvers:
- [x] Generate JWT
- [x] Verify JWT
- [ ] Verify Email
- [x] Get My Profile
- [ ] Update My Profile
- [ ] Toggle driving mode
- [ ] Report location / Orientation
- [ ] Add Place
- [ ] Edit Place
- [ ] Delete Place
- [ ] See nearby Drivers
- [ ] Subscribe to nearby Drivers
- [ ] Request a Ride
- [ ] Get nearby Rides
- [ ] Subscribe to nearby Ride requests
- [ ] Subscribe to Ride status 
- [ ] Get chat room Messages
- [ ] Subscribe to Chat room Messages
- [ ] Send a Chat Message
---
- [ ] Get Ride history
- [ ] See Ride detail