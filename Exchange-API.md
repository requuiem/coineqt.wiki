# Coineqt Exchange API

The exchange API is a comprehensive GraphQL API that allows you to securely manage and facilitate your online payment needs.

A GraphQL API provides predicable and self-documented methods that removes the complexity and/or the bloat that often comes with implementing traditional REST, SOAP or XML driven APIs.

# Table of contents

* [Requirements](#requirements)
* [Deposit flow](#deposit-flow)
* [Withdraw flow](#withdraw-flow)

# Requirements

1) The exchange needs an API key to be able to use the APIs.
2) Basic knowledge of [GraphQL](https://graphql.org/) is helpful, but not strictly necessary.

# Deposit flow

When a customer wants to cash-out to an exchange, CointEqt will call the exchange API to do a transfer between Coineqt exchange account and the customer exchange account.

# Withdraw flow

When a customer wants to top-up his eWallet using an exchange, what he will do is a cash-out in the exchange platform, and the exchange will transfer the customer funds to Coineqt exchange account.

Coineqt will then poll the exchange to detect these transfers so that the customer wallet can be topped up, or the exchange can do a simple Coineqt API call to notify that this transfer was done.

## Mutation

```graphql
mutation {
  merchantDeposit(input: {
    apiKey: "EXCHANGE_API_KEY"
    steamId: "123"
    amount: "13.37"
  }) {
    transaction {
      id
      type
      status
      amount
      userId
      merchantId
      createdAt
      updatedAt
    }
  }
}
```

## Input fields

Name      | Type     | Description
--------- | -------- | -----------
`apiKey`  | `string` | The exchange API key.
`steamId` | `string` | The Steam Id of the user.
`amount`  | `string` | The amount in USD.

## Output

This API will return the created transaction object in the Coineqt platform, which means any field can be selected from said object.