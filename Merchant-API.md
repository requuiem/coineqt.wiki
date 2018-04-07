# Coineqt Merchant API

The merchant API is a comprehensive GraphQL API that allows you to securely manage and facilitate your online payment needs.

A GraphQL API provides predicable and self-documented methods that removes the complexity and/or the bloat that often comes with implementing traditional REST, SOAP or XML driven APIs.

# Table of contents

* [Requirements](#requirements)
* [Deposit flow](#deposit-flow)
* [Withdraw flow](#withdraw-flow)

# Requirements

1) The merchant needs an API key to be able to use the APIs.
2) Basic knowledge of [GraphQL](https://graphql.org/) is helpful, but not strictly necessary.

# Deposit flow

When a customer is making a deposit in the merchant platform, he is effectively making a transfer from his Coineqt eWallet to the merchant platform, which means that the customer will do a withdraw from Coineqt.

*This will transfer funds from the customer's eWallet to the merchant's eWallet.*

The merchant platform will need to provide a form for the customer for him to fill in his Coineqt secret and the amount that he wishes to withdraw, so that the merchant plaform can then do a GraphQL mutation to make a withdraw on Coineqt:

## Mutation

```graphql
mutation {
  merchantWithdraw(input: {
    apiKey: "MERCHANT_API_KEY"
    steamId: "123"
    secret: "CUSTOMER_SECRET"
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
`apiKey`  | `string` | The merchant API key.
`steamId` | `string` | The Steam Id of the user.
`secret`  | `string` | The Coineqt user secret.
`amount`  | `string` | The amount in USD.

## Output

This API will return the created transaction object in the Coineqt platform, which means any field can be selected from said object.

# Withdraw flow

When a customer is making a withdraw in the merchant platform, he is effectively making a transfer from the merchant platform to his Coineqt eWallet, which means that the customer will do a deposit to Coineqt.

*This will transfer funds from the merchant's eWallet to the customer's eWallet, so the merchant needs to make sure that it can cover for customer's withdrawals or they will fail.*

The merchant platform will need to provide a form for the customer for him to fill in the amount that he wishes to deposit, so that the merchant plaform can then do a GraphQL mutation to make a deposit on Coineqt:

## Mutation

```graphql
mutation {
  merchantDeposit(input: {
    apiKey: "MERCHANT_API_KEY"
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
`apiKey`  | `string` | The merchant API key.
`steamId` | `string` | The Steam Id of the user.
`amount`  | `string` | The amount in USD.

## Output

This API will return the created transaction object in the Coineqt platform, which means any field can be selected from said object.