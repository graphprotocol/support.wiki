# Supported Features

## Does The Graph support ERC20 tokens?

It depends. Right now, indexing Ethereum contracts is done by handling Ethereum events. If your ERC20 token contract emits `Transfer` events and others, it is possible to write a subgraph for it.

Supporting _any_ ERC20 token—such as those listed on decentralized exchanges—is planned.

## Does the GraphQL API support aggregates?

Examples would be the number of entities returned or the average value of a field across many entities. This is planned but currently not supported.

# Graph CLI

## When do I need to run `yarn codegen` / `graph codegen`?

It's a good idea to re-run this every time you make a change to the GraphQL schema or the ABIs of your subgraph. This is because `graph codegen` generates AssemblyScript types for all entity types in the schema and all smart contracts and events in the subgraph ABIs.

# Graph Typescript API (graph-ts)

## Can graph-ts Parse JSON?

Yes! Please check out https://github.com/graphprotocol/origin-subgraph/blob/c1125ddc44570a86dbb33633110361d8b8102a08/src/mappings/listings.ts#L68 for an implementation of it. 

## How Can I Read data off IPFS?

You will need the IPFS content hash of the file you are looking for. These start with `Qm`. See https://github.com/graphprotocol/origin-subgraph/blob/c1125ddc44570a86dbb33633110361d8b8102a08/src/mappings/listings.ts#L67 for an implementation

# GraphQL Schemas

## How do I represent Ethereum addresses in the GraphQL schema?

For this, the built-in `Bytes` type can be used. In the GraphQL API for the subgraph, values of type `Bytes` will be represented as hexadecimal strings.

```graphql
type YourType @entity {
  owner: Bytes! # Note: not Address or String
}
```

# Mappings

## How do I use a `BigInt` or `Address` as an entity ID?

Entity IDs need to be strings, so it may not obvious that
```typescript
let entity = new YourType(event.params.id)
```
does not work right away if `event.params.id` is a `BigInt` or `Address`. To convert them to a hexadecimal string that can be used as an entity ID, do
```typescript
let entity = new YourType(event.params.id.toHex())
```

## How do I load an existing entity?

If you are 100% certain that the entity already exists—maybe it is guaranteed that another event that creates it will be called first—, you can do the following:
```typescript
let entity = YourType.load(entityId) as YourType
```

If your goal is to create entities lazily, you can do this:
```typescript
let entity = YourType.load(entityId)
if (entity == null) {
  entity = new YourType(entityId)
}
```

## How do I modify an entity?

After creating or loading an entity, you can read and write its properties as if they were regular JavaScript object fields. You can then save the entity back to the store with `.save()`:
```typescript
// Read
entity.bigNumber + BigInt.fromI32(10)
entity.address

// Write
entity.bigNumber = entity.bigNumber + BigInt.from(5)
entity.address = event.params.address

// Save
entity.save()
```

## How do I update array properties of an entity?

Arrays are defined in the schema as e.g.
```graphql
type YourType @entity {
  numbers: [BigInt!]!
}
```
In mappings, you can then access this prop via `entity.numbers` to read it. Unfortunately, pushing values to this array isn't as easy as
```typescript
// This will not work
entity.numbers.push(BigInt.fromI32(100))
```
This is because `entity.numbers` creates a new array with values converted to types that are easy to work with in AssemblyScript. As a result, you have to explicitly set the prop to a new value:
```typescript
// This will work
let numbers = entity.numbers
numbers.push(BigInt.fromI32(100))
entity.numbers = numbers
```

## When should I use the Ethereum Block and Ethereum Transaction API?
You can access block data with `event.block` and transaction data with `event.transaction`. These are both really valuable to record in your mappings. It is up to you where and when you want to use this data, but adding this data can be very valuable when filtering GraphQL queries. 