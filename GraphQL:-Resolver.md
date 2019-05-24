Work in progress...
Notes to write out specific examples for myself.


Resolver receives four arguments
* obj: the previous object, therefore when querying a root object, it is not needed
* args: related fields in the query
* context: every resolver has a context and holds important contextual information like the current user logged in or access to a database
* info: value which holds field-specific information relevant to the current query.


```graphql
Query: {
  human(obj, args, context, info) {
    return context.db.loadHumanByID(args.id).then(
      userData => new Human(userData)
    )
  }
}
```

Asynchronous resolver
In the above resolver, context is used to provide access to the database, which is used to load the data for a user by the id provided in the argument. Loading data from a database is an asynchronous operation, it returns a Promise. When the database returns the promise, we can construct and return a new Human Object. During execution, GraphQL will wait for Promises, Futures, and Tasks to complete before continuing and will do so with optimal concurrency.

Trivial resolvers



https://graphql.github.io/learn/execution/