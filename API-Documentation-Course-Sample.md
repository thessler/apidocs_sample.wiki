# Sample API Reference Documentation
## Introduction
This is an example of the components of API documentation and is based on Stripe's API. Stripe provides global payment processing. Their [API Reference](https://stripe.com/docs/api) is an excellent example of developer-friendly documentation. The Stripe API architecture is **Representational State Transfer** ([REST](http://en.wikipedia.org/wiki/Representational_State_Transfer)).

## How to Connect to the API
To learn more about how APIs work, open a [free trial account](https://dashboard.stripe.com/register) with Stripe and utilize their test mode.

To connect to the API, use this base URL: [https://](https://api.stripe.com//v1/)

## How to Authenticate the API
1. Log in to your account.
1. Select Test mode in the upper right corner.
1. Select Developers > API keys.
1. Copy the Publishable key to a document for easy access.
1. Select Reveal test key in the Secret key field and copy it to the same document.
 ==Note: You'll use these keys to set up a test environment in [Postman](https://www.postman.com/).==

### Authentication with Bearer token
If you need to authenticate via bearer auth (e.g., for a cross-origin request), use 
`-H  "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT1zdp7dc"` instead of `-u sk_test_4eC39HqLyjWDarjtT1zdp7dc." `

All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

## Requests and Responses of this API
The Stripe API supports `GET`, `POST`, and `DEL` request types. See [HTTP Status Code Summary](https://stripe.com/docs/api/errors) for detailed descriptions of **response** success and error messages.

## Functionality
This is a small example of what you can do with this API:
 - [Create a customer](https://github.com/thessler/apidocs_sample/wiki/Create-a-Customer).
 - [Check an account balance](https://stripe.com/docs/api/balance/balance_retrieve).
 - [Create a refund](https://stripe.com/docs/api/refunds/create).

## Webhooks
[Configure Webhooks](https://stripe.com/docs/webhooks/configure) to enable Stripe to notify your integration when asynchronous events occur.
