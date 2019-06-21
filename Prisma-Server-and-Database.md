### Prisma

Prisma is used to simplify database workflows, it is the data access layer which sits between the application API server and the database.

| Architecture | Description |
|:------|:----------|
| Client | ... |
| Application-API Server| ... |
| Data Access Layer(Prisma) | ... |
| Database | ... |

### Example schema:

#### Update Vendor Schema
 `server/src/schema.graphql` and `server/prisma/datamodel.prisma` add new fields
```graphql
type Vendor {
 id: ID!
 createdAt: DateTime!
 name: String!
 address: String!
 addressTwo: String!
 city: String!
 state: String!
 country: String!
 contact: String!
 postedBy: User
}

type Mutation {
 addVendor(name: String!, contact: String!, address: String!, addressTwo: String!, city: String!, state: 
 String!, country: String!, contact: String!, phone: String!): Vendor! }
```

Update mutation resolver to allow addVendor method to take in new fields
 `server/src/resolvers/Mutation.js` 
```graphql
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
    postedBy: { connect: { id: userId } },
  })
}
```
Run `prisma deploy` to update the graphQL schema and prisma schema.

Run `yarn start` to deploy graphyQl playground and test the new mutation.
Add below query
```graphql
mutation {
  addVendor(
    name: "New Vendor"
    contact: "777-777-777"
    address: "test"
    addressTwo: "test"
    city: "test"
    country: "test"
    state: "test"
  ) {
    id
    name
    contact
    address
    addressTwo
    city
    country
    state
  }
}
```
If the mutation is successful the output will be the data of the new vendor created:

```graphql
{
  "data": {
    "addVendor": {
      "id": "cjvqyveyt1trr0b9578wbc5mh",
      "name": "New Vendor",
      "contact": "777-777-777",
      "address": "test",
      "addressTwo": "test",
      "city": "test",
      "country": "test",
      "state": "test"
    }
  }
}
```


### Prisma Commands

| Commands | Description |
|:------|:----------|
| `prisma deploy` | After making changes to the data model, redeploy the Prisma data model |
| `prisma generate`| Prisma client is based on the data model and needs to be regenerated every time the model is updated|
| `prisma seed`| prisma.yml |
| `prisma export`| will create a zip file to import to new service `prisma import --data __DATA__` |



source: https://www.prisma.io/docs