This is where you would begin creating your API technical writing documentation samples.

# Sample API Documentation
## Introduction
  -> What it is about? What can they use it to accomplish?

## How to Connect to the API
... To connect to the API, you need to use the base URL: https://
You also need to register for an account on xxx.com to be able to get full access.

## How to Authenticate the API
Log in to your account and obtain your API key.
This API supports the following types of authentication:
 - Bearer token 
  If you need to authenticate via bearer auth (e.g., for a cross-origin request), 
use -H 
"Authorization: Bearer sk_test_51N2yayENr4o6vP316b7Tg1BA1aKoAwr57ckVi79emNzBfcocATKYd90z59XIpST643aY70WG7awczFCLTyrhDCa000N0Wy57Se" 

All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

## Requests and Responses of this API
Explain the type of requests that can be used. 
Describe the response.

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

**access_key***
string
Unique access key provided by Rapyd for each authorized user.

**Content-Type***
string
Indicates that the data appears in JSON format.

**salt***
string
Salt for the request signature.

**signature***
string
Signature calculated for each request individually. See [Request Signatures](https://docs.rapyd.net/build-with-rapyd/reference/customer#request-signatures).

**timestamp***
string
Timestamp for the request, in [Unix time](https://docs.rapyd.net/build-with-rapyd/reference-link/glossary).
#### Body Parameters

**Body Parameters**
| Field   |   Type   |   Description   |
|---------|----------|-----------------|
|**address** | string | _Optional_. The customer’s address.|
|**description | string | _Optional_. An arbitrary string that you can attach to a customer object. It is displayed alongside the customer in the dashboard. |

email
optional
Customer’s email address. It’s displayed alongside the customer in your dashboard and can be useful for searching and tracking. This may be up to 512 characters.

metadata
optional dictionary
Set of [key-value pairs](https://stripe.com/docs/api/metadata) that you can attach to an object. This can be useful for storing additional information about the object in a structured format. Individual keys can be unset by posting an empty value to them. All keys can be unset by posting an empty value to metadata.

name
optional
The customer’s full name or business name.

payment_method
optional
The ID of the PaymentMethod to attach to the customer.

phone
optional
The customer’s phone number.



#### Request

`var settings = {`
  `"url": "https://api.stripe.com//v1/customers",`
  `"method": "POST",`
  `"timeout": 0,`
  `"headers": {`
    `"Content-Type": "application/x-www-form-urlencoded",`
    `"Authorization": "Bearer sk_test_51N2yayENr4o6vP316b7Tg1BA1aKoAwr57ckVi79emNzBfcocATKYd90z59XIpST643aY70WG7awczFCLTyrhDCa000N0Wy57Se"`
  `},`
  `"data": {`
    `"address[city]": "Albany",`
    `"address[country]": "US",`
    `"address[line1]": "123 Any Street",`
    `"address[postal_code]": "12345",`
    `"address[state]": "NY",`
    `"balance": "500",`
    `"email": "janedoe@example.com",`
    `"name": "Jane Doe",`
    `"phone": "+12125551212"`
  `}`
`};`

`$.ajax(settings).done(function (response) {`
  `console.log(response);`
`});`




#### Response

`{`
    `"id": "cus_NsI6sOixXKwhyJ",`
    `"object": "customer",`
    `"address": {`
        `"city": "Albany",`
        `"country": "US",`
        `"line1": "123 Any Street",`
        `"line2": null,`
        `"postal_code": "12345",`
        `"state": "NY"`
    `},`
    `"balance": 500,`
    `"created": 1683803908,`
    `"currency": "usd",`
    `"default_source": null,`
    `"delinquent": false,`
    `"description": null,`
    `"discount": null,`
    `"email": "janedoe@example.com",`
    `"invoice_prefix": "9AF24BA2",`
    `"invoice_settings": {`
        `"custom_fields": null,`
        `"default_payment_method": null,`
        `"footer": null,`
        `"rendering_options": null`
    `},`
    `"livemode": false,`
    `"metadata": {},`
    `"name": "Jane Doe",`
    `"next_invoice_sequence": 1,`
    `"phone": "+12125551212",`
    `"preferred_locales": [],`
    `"shipping": null,`
    `"tax_exempt": "none",`
    `"test_clock": null`
`}`


