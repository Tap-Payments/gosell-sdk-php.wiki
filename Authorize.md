To Authorize a credit card, you create an authorize request. You can retrieve the individual authorize as well as list all authorizes. Authorize are identified by a unique random id. Authorize id starts with "auth_".

## Create an Authorize

To authorize a credit card, you create an authorize object. If your API key is in test mode, the card won't actually be authorized, though everything else will occur as if in live mode. (Tap assumes that the authorize would have completed successfully).

```
GoSell\Authorize::create([
  "amount"=> 1,
  "currency"=> "KWD",
  "threeDSecure"=> true,
  "save_card"=> false,
  "description"=> "test description",
  "statement_descriptor"=> "sample",
  "metadata"=> [
    "udf1"=> "test"
  ],
  "reference"=> [
    "transaction"=> "txn_0001",
    "order"=> "ord_0001"
  ],
  "receipt"=> [
    "email"=> false,
    "sms"=> true
  ],
  "customer"=> [
    "first_name"=> "test",
    "middle_name"=> "test",
    "last_name"=> "test",
    "email"=> "test@test.com",
    "phone"=> [
      "country_code"=> "965",
      "number"=> "50000000"
    ]
  ],
  "source"=> [
    "id"=> "src_all"
  ],
  "auto"=> [
    "type"=> "VOID",
    "time"=> 100
  ],
  "post"=> [
    "url"=> "http://your_website.com/posturl"
  ],
  "redirect"=> [
    "url"=> "http://your_website.com/returnurl"
  ]
]);

```

## Retrieve an Authorize

Retrieves the details of an authorize that has previously been created. Supply the unique authorize id that was returned from your previous request, and Tap will return the corresponding authorize information. The same information is returned when creating the authorize.

```
GoSell\Authorize::void($authorize_retrieved->id);
```