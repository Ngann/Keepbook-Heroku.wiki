Work in Progress...

One to Many relationships

```graphql

type Vendor {
  id: ID!
  createdAt: DateTime!
  name: String!
  contact: String!
  address: String!
  addressTwo: String!
  city: String!
  state: String!
  country: String!
  postedBy: User
  bills: [Bill]
  accounts: [Account]
}

type Bill {
  id: ID!
  vendor: String!
  date: String!
  account: String!
  amount: Int!
  postedBy: User
  vendorId: Vendor
  accountId: Account
}


type Mutation {
  createBill(vendor: String, date: String!, account: String!, amount: Int!): Bill
}

function createBill(parent, args, context) {
  return context.prisma.createBill({
    vendor: args.vendor,
    date: args.date,
    account: args.account,
    amount: args.amount,
    vendorId: {connect: {id: args.vendor}},
    accountId: {connect: {id: args.account}},
  })
}

function vendorId(parent, args, context){
  return context.prisma.bill({id: parent.id}).vendorId()
}

function bills(parent, args, context) {
  return context.prisma.vendor({ id: parent.id }).bills()
}

```

### Type System

#### Scalar Types
* Int : A signed 32-bit integer
* Float: 
* String : 
* Boolean: true or false

#### Custom Scalar Types


#### Enumeration Types

```graphql
enum Status {
  Active
  Inactive
}
```

#### Interfaces

Interface Vendor includes certain set of fields and in order to implement the interface the types must be satisfied.

```graphql
interface Vendor {
  id: ID!
  name: String!
  bills: [Vendor]
}
```
Types which might implement Vendor, needs to have these exact fields.You may add extra fields as well.

```graphql
type Active implements Vendor {
  id: ID!
  name: String!
  bills: [Vendor]
  totalDue: Int
}

/// still wrapping my head around interfaces, WIP
query ActiveVendorDue($ep: Vendor!) {
  placeholder(vendor: $ep) {
    name
    ... on Active {
      totalDue
    }
  }
}
{
  "ep": "Vendor One"
}
```

#### Union Type

```graphql
 union SearchResult = Vendor | Active | Due

{
  search(text: "an") {
    __typename
    ... on Human {
      name
      height
    }
    ... on Droid {
      name
      primaryFunction
    }
    ... on Starship {
      name
      length
    }
  }
}

{
  "data": {
    "search": [
      {
        "__typename": "Human",
        "name": "Han Solo",
        "height": 1.8
      },
      {
        "__typename": "Human",
        "name": "Leia Organa",
        "height": 1.5
      },
      {
        "__typename": "Starship",
        "name": "TIE Advanced x1",
        "length": 9.2
      }
    ]
  }
}

```

#### Input Type
You can pass complex objects


```graphql
input ReviewInput {
  stars: Int!
  commentary: String
}
```

Example: 
String : is a built in scalar type
String! : exclamation mark is non-nullable and will always give a value in a query.
[Vendor!]! : an array of Vendor objects, non-nullable.

https://graphql.github.io/learn/schema/

