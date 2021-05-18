## Object Methods
Here most of the useful Object methods are covered.

You can declare a `JsObject` simply-
```php
$object = new JsObject([
    'name' => 'John Doe',
    'email' => 'john@example.com',
    'age' => 24,
    'gender' => 'male'
]);

or 

$object = new JsObject([1, 2, 3, 4]); // In this case the object will be [0 => 1, 1 => 2, 2 => 3, 3 => 4]
```
Note that the `$object` here is not a native *PHP* object or stdClass, rather it's an instance of `JsObject`. But don't worry, you can perform operations like-

```php
$name = $object->name;
$email = $object->email;

print_r($name); // "John Doe"
print_r($email); // "john@example.com"
```

You can change or set new value in the `$object` like native.
```php
// Changing existing value
$object->name = 'Alice Bob';
print_r($object->name); // "Alice Bob"

// Set a new value.
$object->phone = '12345678';
print_r($object->phone); // "12345678" 
```

Even you can iterate through the `$array` like native array.
```php
foreach ($object as $key => $value)
{
    echo $key . " => " . $value . "\n";
}

// Output:
// "name" => "Alice Bob"
// "email" => "john@example.com"
// "age" => 24
// "gender" => "male"
// "phone" => "12345678"
```

But note that, if you want to get the raw PHP object i.e. an `stdClass` object then use the `->get()` method.
```php
$elements = $object->get();
print_r($elements);
// Expected output:

//stdClass Object (
//  [name] => Alice Bob
//  [email] => john@example.com
//  [age] => 24
//  [gender] => male
//  [phone] => 12345678
//)
```
Now you can perform any native PHP methods on the `$elements` object.