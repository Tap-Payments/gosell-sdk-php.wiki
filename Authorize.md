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

## Update an Authorize 

Updates the specified authorize by setting the values of the parameters passed. Any parameters not provided will be left unchanged.

This request accepts only the description, metadata and receipt arguments.

```
$authorize_updated = GoSell\Authorize::update($authorize_retrieved->id,[
  "description"=> "Test",
  "receipt"=> [
    "email"=> false,
    "sms"=> false
  ],
  "metadata"=> [
    "udf2"=> "test update"
  ]
]);

var_dump($authorize_updated);
```

## Void an Authorize

Void the existing authorize by given authorize id

```
$authorize_void = GoSell\Authorize::void($authorize_retrieved->id);
```

## List all Authorize

Returns a list of authorizes you’ve previously created. The authorizes are returned in sorted order, with the most recent authorizes appearing first.

```
$authorize_all = GoSell\Authorize::all([
  "period"=> [
    "date"=> [
      "from"=> time() - (30 * 24 * 60 * 60),//last 30 days
      "to"=> time() + (30 * 24 * 60 * 60)//next 30 days
    ]
  ],
  "status"=> "",
  "starting_after"=> "",
  "limit"=> 25
]);

var_dump($authorize_all);
```