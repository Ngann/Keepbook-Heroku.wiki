Work in Progress...

GraphQL service query language for your API. It first starts by defining types and fields on those types. Once those types are defined, you are able to query and mutate the types.


#### Queries and Mutations
You can query for data type such as string or Objects, and make sub-selection of the object. GraphQl queries can access related objects and their fields which allows you to fetch more data in one request. In classic REST architecture, you would have to make multiple API calls.

Example: The query below looks to type vendors and pulls information from the vendor object. The postedBy the user object, we can select additional fields on the user object such as name, id, and email. In this case, getting the name and/or user id of the user who created the vendor record.

```graphql
query {
  vendors {
    id
    name
    contact
    address
    createdAt
    postedBy {
      name
    }
  }
}

Response:
 { "data" :{
     "vendors" :[
      {
        "id": "cjvsc75sg68ym0b22snddhtmc",
        "name": "Ngan Vendor tataskj",
        "contact": "777-777-777",
        "address": "test",
        "addressTwo": "test agin",
        "createdAt": "2019-05-17T17:08:32.656Z",
        "postedBy": {
          "name": "ngan"
      }
    }
  ]
 }

```

Arguments
Example:



Aliases
Example:


Fragement
Example:

Operation name
Exmaple:

