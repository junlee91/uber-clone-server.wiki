### GraphQL-Yoga
[`graphql-yoga`](https://github.com/prismagraphql/graphql-yoga) is similar to [`create-react-app`](https://github.com/facebook/create-react-app) for graphql projects and it based on the following libraries & tools:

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

### API and Schema
Example graphql api file structure
```
.
+-- src
|   +-- api
|       +-- sayHello
|           +-- sayHello.graphql
|           +-- sayHello.resolvers.ts
```

### Merge schemas
`merge-graphql-schemas`: Combine schemas and types in all folders and merge into one

[`schema.ts`](https://github.com/junlee91/uber/blob/master/src/schema.ts)

### graphql to TypeScript
Installation: `yarn add graphql-to-typescript gql-merge --dev`

```
"scripts": {
  pretypes - automagically run before running 'types'
  types - copy all graphql files and convert to typescript definition, takes only one argument
}
```
[`package.json`](https://github.com/junlee91/uber/blob/master/package.json)

### Mutation
Mutation modifies the state
```
type Mutation {
   name: (params)
}
```