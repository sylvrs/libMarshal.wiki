# Custom Parsing
In this library, parsing is done by using the `Parseable` interface. This interface is simple and only consists of two methods:
- `parse(mixed $data)` - This takes in the raw data and returns it as a parsed form (whatever that may be).
- `serialize(mixed $data)` - This takes in the parsed data and returns it back into a raw form.

By default, the `Parseable` interface accepts the `mixed` type (though it allows for using PHPStan templates to specify the type). This can be restricted further by using any of the sub-interfaces of `Parseable`.
These sub-interfaces are all primitives and each modify the parameters through annotation while also changing the return type where applicable.

Custom parsers are extremely useful when you want to marshal/unmarshal data from an outside class, parse objects to/from a primitive type, etc.

## Interfaces
The full list of parseable interfaces are:
- `ArrayParseable` - This is a parseable type that accepts an array.
- `BooleanParseable` - This is a parseable type that accepts a boolean.
- `FloatParseable` - This is a parseable type that accepts a float.
- `IntParseable` - This is a parseable type that accepts an integer.
- `ObjectParseable` - This is a parseable type that accepts an object.
- `StringParseable` - This is a parseable type that accepts a string.

## Usage
After selecting the proper interface that fits your use case, you can implement the interface and use your own logic to parse/serialize the data. An example of this is shown below:
```php
class MyParser implements Parseable {
    public function parse(mixed $data) : mixed {
        return $data;
    }
    
    public function serialize(mixed $data) : mixed {
        return $data;
    }
}
```

From there, all you need to do is pass the class string to the `Field` attribute like so:
```php
#[Field(parser: MyParser::class)]
public string $name;
```
If used correctly, the parser is a very powerful tool that allows for a lot of flexibility in how you can use the library.

## ElementParser
To ensure that an array of objects can be encoded/decoded, an abstract class named `ElementParser` was added. This allows a list of array items to be iterated and parsed through a uniform process.

As an example, let's say that you have a player data class wants to encode/decode an array of `Item`s (an outside class) like so:
```php
class PlayerData {
	use MarshalTrait;
	public function __construct(
		#[Field] protected string $username,
		#[Field] protected array $items = [],
	) {}
}
```
By default, whatever data was stored when unmarshalling will not be transformed. This results in having to either:
- Implement a custom parser that implements `ArrayParseable` that has to iterate through each and parse them individually (easier, but still not entirely idiomatic) 
- Transform the data after it is constructed (likely complicated and/or difficult)

```php
/** @extends ElementParser<Item> */
class ItemParser extends ElementParser {

	/**
	 * @param mixed $key
	 * @param array $value
	 * @return Item
	 */
	public function parseElement(mixed $key, mixed $value): Item {
		return Item::jsonDeserialize($value);
	}

	/**
	 * @param mixed $key
	 * @param Item $value
	 * @return array
	 */
	public function serializeElement(mixed $key, mixed $value): array {
		return $value->jsonSerialize();
	}
}
```
This can then be implemented back into the player data class like so:
```php
class PlayerData {
	use MarshalTrait;

	/**
	 * @param string $username
	 * @param Item[] $items
	 */
	public function __construct(
		#[Field] protected string $username,
		#[Field(parser: ItemParser::class)] protected array $items = [],
	) {}
}
```


## Roadmap
As PHP 8.1 support gains traction, support for anonymous parsing will be added. As a concept, this would transform the above example into something like:
```php
class PlayerData {
	use MarshalTrait;

	/**
	 * @param string $username
	 * @param Item[] $items
	 */
	public function __construct(
	    #[Field]
            protected string $username,
            #[Field(parser: new ElementParser(fn(mixed $value) => Item::jsonDeserialize($value), fn(mixed $value) => $value->jsonSerialize()))]
            protected array $items = [],
	) {}
}
```