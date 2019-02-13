## How do I use a `BigInt` or `Address` as an entity ID?

Entity IDs need to be strings, so it may not obvious that
```typescript
let entity = new YourType(event.params.id)
```
does not work right away if `event.params.id` is a `BigInt` or `Address`. To convert them to a hexadecimal string that can be used as an entity ID, do
```typescript
let entity = new YourType(event.params.id.toHex())
```

## How do I represent Ethereum addresses in the GraphQL schema?

For this, the built-in `Bytes` type can be used. In the GraphQL API for the subgraph, values of type `Bytes` will be represented as hexadecimal strings.

```graphql
type YourType @entity {
  owner: Bytes! # Note: not Address or String
}
```