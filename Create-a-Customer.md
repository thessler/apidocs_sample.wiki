The information required to create recurring charges and track payments that belong to a customer is stored in the [Customer object](https://stripe.com/docs/api/customers).

## Create a customer
The end-point for this operation is `POST` `{{baseUrl}}/v1/customers`

### Headers
Refer to [Authentication](https://stripe.com/docs/api/authentication).

### Body Parameters

| Field   |   Type   |   Description   |
|:---------|:----------:|:-----------------|
|**address** | string | _Optional_. The customer’s address.|
|**description** | string | _Optional_. An arbitrary string that you can attach to a customer object. It is displayed alongside the customer in the dashboard. |
| **email** | string  | _Optional_. | Customer’s email address. It’s displayed alongside the customer in your dashboard and can be useful for searching and tracking. This may be up to 512 characters. |
| **metadata** | string | _Optional_. | Set of [key-value pairs](https://stripe.com/docs/api/metadata) that you can attach to an object. This can be useful for storing additional information about the object in a structured format. Individual keys can be unset by posting an empty value to them. All keys can be unset by posting an empty value to metadata. |
|**name** | string | _Optional_. | The customer’s full name or business name. |
|**payment_method** | _Optional_. | The ID of the PaymentMethod to attach to the customer. |
|**phone** | _Optional_. | The customer’s phone number. |



### Sample Request (JSON)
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



### Sample Response (JSON)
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


If the create parameters are invalid, the response will contain an [error code](https://stripe.com/docs/api/customers/create#errors). 