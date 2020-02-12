Customers allow you to perform charges or authorize and track multiple charges or authorize that are associated with the same customer. The SDK allows you to create, delete, and update your customers. 

## Create Customer
Creates a new customer by passing the customer information as an array. Returns a customer object.

```
$customer_created = GoSell\Customers::create([
  "first_name"=> "test",
  "middle_name"=> "test",
  "last_name"=> "test",
  "email"=> "test@test.com",
  "phone"=> [
    "country_code"=> "965",
    "number"=> "00000000"
  ],
  "description"=> "test",
  "metadata"=> [
    "udf1"=> "test"
  ],
  "currency"=> "KWD"
]);

echo '<pre>';var_dump($customer_created);
```

## Retrieve a Customer

Retrieves the details of an existing customer. You need only supply the unique customer identifier that was returned upon customer creation.

```
$retrieved_customer = GoSell\Customers::retrieve($customer_created->id);

var_dump($retrieved_customer);
```

