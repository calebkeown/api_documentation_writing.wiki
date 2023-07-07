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

Test mode secret keys have the prefix `sk_test_` and live mode secret keys have the prefix `sk_live_`. Alternatively, you can use [restricted API keys](https://stripe.com/docs/keys#limiting-access-with-restricted-api-keys) for granular permissions.

*Note:* Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, or anywhere else.

Authentication to the API is performed via [HTTP Basic Auth](http://en.wikipedia.org/wiki/Basic_access_authentication). Provide your API key as the basic auth username value. You don't need to provide a password.

To authenticate via bearer auth (e.g., for a cross-origin request), use `-H "Authorization: Bearer sk_test_51NNvUlHrcHyBqwYWAsAoV7eDEaDMSbLtfstySwQZGGJSr5s0EWITtfFjhRljI5IIBE7f0tzemTapxuESpqZ3l3Qh00wbzzjPfx"` instead of `-u sk_test_51NNvUlHrcHyBqwYWAsAoV7eDEaDMSbLtfstySwQZGGJSr5s0EWITtfFjhRljI5IIBE7f0tzemTapxuESpqZ3l3Qh00wbzzjPfx`.

You must make all API requests over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

## Requests and responses for the Stripe API
You can use a variety of requests for the Stripe API, including `Get`, `Post`, and `Head`.

Many objects allow you to request additional information as an expanded response by using the expand request parameter. This parameter is available on all API requests, and applies to the response of that request only.

In many cases, an object contains the ID of a related object in its response properties. For example, a `Charge` may have an associated `Customer` ID. Those objects can be expanded inline with the `expand` request parameter. ID fields that can be expanded into objects are noted in this documentation with the `expandable` label.

In some cases, such as the Issuing Card object's `number` and `cvc` fields, there are available fields that are not included in responses by default. You can request these fields as an expanded response by using the `expand` request parameter. Fields that can be included in an expanded response are noted in this documentation with the `expandable` label.

You can use the `expand` param on any endpoint which returns expandable fields, including list, create, and update endpoints.

Expansions have a maximum depth of four levels (so for example, when listing charges, `data.invoice.subscription.default_source` is the deepest allowed).

*Note*: You can expand multiple objects at once by identifying multiple items in the expand array.

## Functionality
Use the Stripe API to check the balance on a credit card, create charges, work with customers, and deal with disputes.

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

Use the mandatory parameter `balancecheck`.

### Charges
Use the `Charges` request to move money into your Stripe account.
You can perform `Get` and `Post` operations with this API request. The end point for this operation is `{{baseUrl}}/v1/charges`.
The response will return standard codes.

Response code `200 OK`:

`{
    "object": "list",
    "data": [
        {
            "id": "ch_3NNvtnHrcHyBqwYW1hdNnqaE",
            "object": "charge",
            "amount": 100,
            "amount_captured": 0,
            "amount_refunded": 0,
            "application": null,
            "application_fee": null,
            "application_fee_amount": null,
            "balance_transaction": null,
            "billing_details": {
                "address": {
                    "city": null,
                    "country": null,
                    "line1": null,
                    "line2": null,
                    "postal_code": null,
                    "state": null
                },
                "email": null,
                "name": null,
                "phone": null
            },
            "calculated_statement_descriptor": null,
            "captured": false,
            "created": 1687949219,
            "currency": "gbp",
            "customer": null,
            "description": "My First Test Charge (created for API docs)",
            "destination": null,
            "dispute": null,
            "disputed": false,
            "failure_balance_transaction": null,
            "failure_code": null,
            "failure_message": null,
            "fraud_details": {},
            "invoice": null,
            "livemode": false,
            "metadata": {},
            "on_behalf_of": null,
            "order": null,
            "outcome": null,
            "paid": true,
            "payment_intent": null,
            "payment_method": "card_1NNvtnHrcHyBqwYWJwfZvrbo",
            "payment_method_details": {
                "card": {
                    "brand": "visa",
                    "checks": {
                        "address_line1_check": null,
                        "address_postal_code_check": null,
                        "cvc_check": "pass"
                    },
                    "country": "US",
                    "exp_month": 8,
                    "exp_year": 2024,
                    "fingerprint": "M4PaStGm0ykf9F4i",
                    "funding": "credit",
                    "installments": null,
                    "last4": "4242",
                    "mandate": null,
                    "network": "visa",
                    "network_token": {
                        "used": false
                    },
                    "three_d_secure": null,
                    "wallet": null
                },
                "type": "card"
            },
            "receipt_email": null,
            "receipt_number": null,
            "receipt_url": "https://pay.stripe.com/receipts/payment/CAcaFwoVYWNjdF8xTk52VWxIcmNIeUJxd1lXKLLPn6UGMgZrJv6-8dU6LBassLGHaTl-YC7SdZB44Ka3XC9738gN_-_9ji7zIk9JWZtZwhcIMmERTy-c",
            "refunded": false,
            "review": null,
            "shipping": null,
            "source": {
                "id": "card_1NNvtnHrcHyBqwYWJwfZvrbo",
                "object": "card",
                "address_city": null,
                "address_country": null,
                "address_line1": null,
                "address_line1_check": null,
                "address_line2": null,
                "address_state": null,
                "address_zip": null,
                "address_zip_check": null,
                "brand": "Visa",
                "country": "US",
                "customer": null,
                "cvc_check": "pass",
                "dynamic_last4": null,
                "exp_month": 8,
                "exp_year": 2024,
                "fingerprint": "M4PaStGm0ykf9F4i",
                "funding": "credit",
                "last4": "4242",
                "metadata": {},
                "name": null,
                "tokenization_method": null,
                "wallet": null
            },
            "source_transfer": null,
            "statement_descriptor": null,
            "statement_descriptor_suffix": null,
            "status": "succeeded",
            "transfer_data": null,
            "transfer_group": null
        }
    ],
    "has_more": false,
    "url": "/v1/charges"
}`

There are no mandatory parameters for this request.