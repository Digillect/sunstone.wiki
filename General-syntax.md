Sunstone is developed with Ruby programming language since Ruby is very suitable for creation of DSLs - that’s why Sunstone components are defined using Ruby with specific extensions to make interaction with Kubernetes objects easy and fast.

While general information about Ruby can be found at <https://www.ruby-lang.org/en/documentation/> , let’s review some basic (and important) parts of the language.

## Notable Constants

### Null value

Unlike in many other languages, a null value in Ruby __is__ the instance of class `NilClass`, so it can have its own methods. As a result, there are no ‘Null Reference Exceptions’ in Ruby, only ‘NoMethod Errors’ when you attempt to call a method on an instance of `NilClass`, which is much more descriptive. The only instance of the `NilClass` is represented by the keyword `nil`.

### Boolean

There are two Boolean constants: `true` and `false` declared as keywords. However, any value or constant can be used when Boolean is required. `nil` and `false` resolves to `false`, everything else (including empty strings, arrays, zeros and like) resolves to `true`.

### Integers

As expected, integers are declared using digits: `12345`. To make an Integer more readable underscore sign can be used to separate thousands: `12_345`.

### Strings

Strings are sequences of characters enclosed in single or double quotes, however, in Ruby it is a good tone to enclose simple strings in single quotes (`’hello’`, `’Can I have a cheezburgerh?’`) and keep double quotes for the in-string Interpolation (embedding other values into the string). For example `"The word ‘Hello’ is #{‘Hello’.length} characters long"` will be `"The world ‘Hello’ is 5 characters long"`.

### Symbols

Symbols are like constant strings and used widely throughout the Ruby programs as identifiers, option keys and like. Symbols is an identifier or quoted string that starts with a colon: `:hello`, `:’Can I have a cheezburgerh?’`.

## Blocks

Blocks are the super-power of Ruby. Almost any method can receive a block. Blocks are written using `do … end` construct, for example:

```ruby
R.config_map :test do
end
```

is the call to the `config_map` method of `R`, with one argument `:test` and a block, that will be executed as a part of `config_map` method flow.
