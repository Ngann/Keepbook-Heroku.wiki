**Prisma**

> Prisma is a used to simplify database workflows, it is the data access layer which sits between the application API server and the database.

**Architecture** 
> Client
> Application-API Server
> Data Access Layer(Prisma)
> Database

After making changes to the datamodel, redeploy the Prisma datamodel
>`prisma deploy`
Prisma client is based on the datamodel, and needs to be regenerated everytime the model is updated
>`prisma generate`


##Example schema:

### Update Vendor Schema
 `server/src/schema.graphql` and `server/prisma/datamodel.prisma` add new fields
    ```
    type Vendor {
      id: ID!
      createdAt: DateTime!
      name: String!
      address: String!
      addressTwo: String!
      city: String!
      state: String!
    #  country: String!
      contact: String!
      phone: String!
      postedBy: User
    }

    type Mutation {
    addVendor(name: String!, contact: String!, address: String!, addressTwo: String!, city: String!, state: String!, country: String!, contact: String!, phone: String!): Vendor! }
    ```
Update mutation resolver to allow addVendor method to take in new fields
 `server/src/resolvers/Mutation.js` Update addVendor mutation to include new fields
  ```
  function addVendor(parent, args, context, info) {
  const userId = getUserId(context)
  return context.prisma.createVendor({
    name: args.name,
    contact: args.contact,
    address: args.address,
    addressTwo: args.addressTwo,
    city: args.city,
    state: args.state,
    country: args.country,
    phone: args.phone,
    postedBy: { connect: { id: userId } },
  })
}
  ```
Run `prisma deploy` to update the graphQL schema and prisma schema
Run `yarn start` to deploy graphyQl playground and test the new mutation
Add below query
```
mutation {
  addVendor(
    name: "New Vendor"
    contact: "777-777-777"
    address: "test"
    addressTwo: "test"
    city: "test"
    country: "test"
    phone: "test"
    state: "test"
  ) {
    id
    name
    contact
    # address
    # addressTwo
    # city
    # country
    # phone
    # state
  }
}
```


https://www.prisma.io/docs