# Sample Stripe API Documentation
## Introduction

Stripe is a software platform that enables millions of businesses of all sizes to use its software and APIs to accept payments, send payouts, and manage their businesses online.

The Stripe API is organized around the [REST framework](http://en.wikipedia.org/wiki/Representational_State_Transfer). Our API has predictable resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes, authentication, and verbs.

You can use the Stripe API in test mode, which doesn't affect your live data or interact with the banking networks. The API key you use to [authenticate](https://stripe.com/docs/api#authentication) the request determines whether the request is in live mode or test mode.

The Stripe API doesn't support bulk updates. You can work on only one object per request.

## How to connect to the Stripe API

Connect to the Stripe API by going to the base URL `https://api.stripe.com`. To be able to get full access to the API, you need to register for an account on [our website](https://stripe.com).

## How to authenticate to the Stripe API

The Stripe API uses [API keys](https://stripe.com/docs/keys) to authenticate requests. You can view and manage your API keys in [the Stripe Dashboard](https://stripe.com/login?redirect=/account/apikeys).

Test mode secret keys have the prefix sk_test_ and live mode secret keys have the prefix sk_live_. Alternatively, you can use [restricted API keys](https://stripe.com/docs/keys#limiting-access-with-restricted-api-keys) for granular permissions.

*Note:* Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, or anywhere else.

Authentication to the API is performed via [HTTP Basic Auth](http://en.wikipedia.org/wiki/Basic_access_authentication). Provide your API key as the basic auth username value. You don't need to provide a password.

To authenticate via bearer auth (e.g., for a cross-origin request), use -H "Authorization: Bearer sk_test_51NNvUlHrcHyBqwYWAsAoV7eDEaDMSbLtfstySwQZGGJSr5s0EWITtfFjhRljI5IIBE7f0tzemTapxuESpqZ3l3Qh00wbzzjPfx" instead of -u sk_test_51NNvUlHrcHyBqwYWAsAoV7eDEaDMSbLtfstySwQZGGJSr5s0EWITtfFjhRljI5IIBE7f0tzemTapxuESpqZ3l3Qh00wbzzjPfx.

You must make all API requests over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

## Requests and responses for the Stripe API
 -> What requests can you use; what responses can you expect;
## Functionality
 -> What can you do with the Stripe API as a developer (check balance on a credit card, create charges, work with customers, deal with disputes, files etc. Write about one functionality at a time)
### Balance
Use the **Balance** request to find out how much money is available on a credit card.
You can perform a `GET` operation only with this API request. The end point for this operation is `{{baseUrl}}/v1/balance`.
The response will return standard codes.

Response Code `200 OK`:

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

### Parameters

Use the mandatory parameter `balancecheck`. what its value/type is; any prefixed values; example.