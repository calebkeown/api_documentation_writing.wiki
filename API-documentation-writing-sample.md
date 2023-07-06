This is Caleb Keown's technical writing portfolio.

# Sample Stripe API Documentation
## Introduction
 -> What is Stripe; what this API is all about; what this API can be used for.
## How to connect to the Stripe API
 -> Give the base URL; you need to register for an account on stripe.com to be able to get full access to the API.
## How to authenticate to the Stripe API
 -> instructions on how to get to and obtain the API key; what types of authentication Stripe supports (bearer token etc.), give an example of how each might look;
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

`parameter1` (give it the name developers tell you) - use it when..., what its value/type is; whether it's optional or mandatory; any prefixed values; example.