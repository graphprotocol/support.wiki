## How do I turn a `BigInt` or an `Address` into an entity ID?

Entity IDs need to be strings, so it may not obvious that
```typescript
let entity = new YourType(event.params.id)
```
does not work right away if `event.params.id` is a `BigInt` or `Address`. To convert them to a hexadecimal string that can be used as an entity ID, do
```typescript
let entity = new YourType(event.params.id.toHex())
```

## How do I represent Ethereum addresses in the GraphQL schema?

For this, the built-in `Bytes` type can be used.

```graphql
type YourType @entity {
  owner: Bytes! # Note: not Address or String
}
```