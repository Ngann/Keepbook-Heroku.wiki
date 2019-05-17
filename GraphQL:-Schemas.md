Work in Progress...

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