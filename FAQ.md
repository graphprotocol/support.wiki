## How to best represent Ethereum addresses in the GraphQL schema?

For this, the built-in `Bytes` type can be used.

```graphql
type YourType @entity {
  owner: Bytes! # Note: not Address or String
}
```