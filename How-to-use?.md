# How to use?
The main focus of this library was to be an simple and idiomatic ways to transform classes. To achieve this, the library uses two main items:
- `MarshalTrait` - A trait that implements the logic and methods behind the class
- `Field` - An attribute that determines which properties are transformed

## MarshalTrait
This trait is the logic behind the marshaling/unmarshaling of objects. Like any other trait, you can use it through `use MarshalTrait`.
Furthermore, this trait gives you access to two methods:
- A class method: `marshal()` - Marshals the data into an array
- A static method: `unmarshal(array $data, bool $strict)` - Unmarshals the data back into an object

## Field
This attribute is one of the largest parts of the library as it is what determines what `MarshalTrait` marshals/unmarshals.
If a property is not annotated with this attribute, it will not be handled.

The Field attribute accepts one argument: `name`. If no name is specified, `MarshalTrait` will use the property name as the name to marshal/unmarshal with.

As examples:
```php
#[Field]
public string $name; // When encoded, it will output to ["name" => x]
#[Field(name: "Specific Name")]
public string $specificName; // When encoded, it will output to ["Specific Name" => x]
public string $hiddenName; // This field will not be included in either marshalling methods.
```