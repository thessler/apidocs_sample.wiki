This is where you would begin creating your API technical writing documentation samples.

#Sample API Documentation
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
instead of -u 
sk_test_51N2yayENr4o6vP316b7Tg1BA1aKoAwr57ckVi79emNzBfcocATKYd90z59XIpST643aY70WG7awczFCLTyrhDCa000N0Wy57Se.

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