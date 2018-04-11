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

When a customer is making a deposit in the merchant platform, he is effectively making a transfer from his Coineqt eWallet to the merchant eWallet, which means that the merchant platform will do a withdraw in Coineqt.

1. The merchant platform will need to provide a form for the customer for him to fill in the amount that he wishes to deposit.
2. After the user selects an amount, the merchant plaform needs to do GraphQL mutation to make a withdraw in Coineqt.
3. Coineqt will then create a transaction in a `pending_approval` status that the customer needs to approve in Coineqt platform. A URL can be provided to the customer to make this process easier.
4. After the customer approves or declines this transaction, Coineqt will make a HTTP POST request to the given `notifyUrl` with the new status of the transaction, so that the merchant can either give balance to the user or ignore depending on whether he approved or declined. The body of the request is a simple JSON object with transaction `id`, `type`, `status` and `amount`. **Do not process this request more than once if you receive it multiple times. Make sure your response is idempotent.**

## Mutation

```graphql
mutation {
  merchantWithdraw(input: {
    apiKey: "MERCHANT_API_KEY"
    steamId: "123"
    amount: "13.37"
    notifyUrl: "MERCHANT_NOTIFY_URL"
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

Name        | Type     | Description
----------- | -------- | -----------
`apiKey`    | `string` | The merchant API key.
`steamId`   | `string` | The Steam Id of the user.
`amount`    | `string` | The amount in USD.
`notifyUrl` | `string` | The notification URL to send transaction updates. (optional)

## Output

This API will return the created transaction object in the Coineqt platform, which means any field can be selected from said object.

# Withdraw flow

When a customer is making a withdraw in the merchant platform, he is effectively making a transfer from the merchant eWallet to his Coineqt eWallet, which means that the merchant platform will do a deposit in Coineqt.

*The merchant needs to make sure that it can cover for customer's withdrawals or they will fail.*

1. The merchant platform will need to provide a form for the customer for him to fill in the amount that he wishes to withdraw.
2. After the user selects an amount, the merchant plaform needs to do GraphQL mutation to make a deposit in Coineqt.
3. Coineqt will then create a transaction in a `completed` status. A URL can be provided to the customer for him to double check the transaction details.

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