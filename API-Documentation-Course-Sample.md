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

This API supports the following types of authentication:
 - Bearer token. If you need to authenticate via bearer auth (e.g., for a cross-origin request), use 
`-H  "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT1zdp7dc"` instead of `-u sk_test_4eC39HqLyjWDarjtT1zdp7dc." `

All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

## Requests and Responses of this API
The Stripe API supports `GET`, `POST`,  and `DEL` request types. See [HTTP Status Code Summary](https://stripe.com/docs/api/errors) for detailed descriptions of **response** success and error messages.

## Functionality
What you can do with this API:
 - Create a Customer
 - Check account balance.
 - Send payments.
 - Request a refund.

### Create a Customer
End-point for this operation is:

`POST` `{{baseUrl}}/v1/customers`


#### HEADERS
Refer to [Authentication](https://stripe.com/docs/api/authentication).



#### Body Parameters

| Field   |   Type   |   Description   |
|:---------|:----------:|:-----------------|
|**address** | string | _Optional_. The customer’s address.|
|**description** | string | _Optional_. An arbitrary string that you can attach to a customer object. It is displayed alongside the customer in the dashboard. |
| **email** | string  | _Optional_. | Customer’s email address. It’s displayed alongside the customer in your dashboard and can be useful for searching and tracking. This may be up to 512 characters. |
| **metadata** | string | _Optional_. | Set of [key-value pairs](https://stripe.com/docs/api/metadata) that you can attach to an object. This can be useful for storing additional information about the object in a structured format. Individual keys can be unset by posting an empty value to them. All keys can be unset by posting an empty value to metadata. |
|**name** | string | _Optional_. | The customer’s full name or business name. |
|**payment_method** | _Optional_. | The ID of the PaymentMethod to attach to the customer. |
|**phone** | _Optional_. | The customer’s phone number. |



#### Request
```json
{
  {
  "url": "https://api.stripe.com//v1/customers",
  "method": "POST",
  "timeout": 0,
  "headers": {
    "Content-Type": "application/x-www-form-urlencoded",
    "Authorization": "Bearer sk_test_51N2yayENr4o6vP316b7Tg1BA1aKoAwr57ckVi79emNzBfcocATKYd90z59XIpST643aY70WG7awczFCLTyrhDCa000N0Wy57Se"
  },
  "data": {
    "address[city]": "Albany",
    "address[country]": "US",
    "address[line1]": "123 Any Street",
    "address[postal_code]": "12345",
    "address[state]": "NY",
    "balance": "500",
    "email": "janedoe@example.com",
    "name": "Jane Doe",
    "phone": "+12125551212"
  }
}

```



#### Response
```json
{
    "id": "cus_NsI6sOixXKwhyJ",
    "object": "customer",
    "address": {
        "city": "Albany",
        "country": "US",
        "line1": "123 Any Street",
        "line2": null,
        "postal_code": "12345",
        "state": "NY"
    },
    "balance": 500,
    "created": 1683803908,
    "currency": "usd",
    "default_source": null,
    "delinquent": false,
    "description": null,
    "discount": null,
    "email": "janedoe@example.com",
    "invoice_prefix": "9AF24BA2",
    "invoice_settings": {
        "custom_fields": null,
        "default_payment_method": null,
        "footer": null,
        "rendering_options": null
    },
    "livemode": false,
    "metadata": {},
    "name": "Jane Doe",
    "next_invoice_sequence": 1,
    "phone": "+12125551212",
    "preferred_locales": [],
    "shipping": null,
    "tax_exempt": "none",
    "test_clock": null
}
```
