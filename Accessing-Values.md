* [Accessing Named Values](#accessing_named_values)
* [Accessing Nameless Arguments](#accessing_nameless_arguments)
* [Accessing Unparsed Arguments](#accessing_unparsed_arguments)

<a name="accessing_named_values"></a>

## Accessing Named Values

To access named values, use [value accessors](#value_accessors) or [value hashes](#value_hashes).

<a name="value_accessors"></a>

### Value Accessors

If you define a named value, a corresponding value accessor is automatically defined. 

A value accessor name is determined by a value name. Any leading minus signs (`-`) are eliminated and other minus signs are converted to underscore letters (`_`). For example, `--option-name` is converted to `option_name`.

If a value type is Bool, the corresponding accessor name has a trailing `?` mark.

```crystal
class Model < Optarg::Model
  string "-s"
  bool "-b"
  array "-a"
  arg "arg"
  arg_array "args"
end

result = Model.parse(%w(-s foo -b -a bar -a baz blep blah boop))
result.s # "foo"
result.b? # true
result.a # ["bar", "baz"]
result.arg # "blep"
result.args # ["blah", "boop"]
```

If a value type is Bool and the value is undefined, the corresponding value accessor returns false.

```crystal
class Model < Optarg::Model
  bool "-b"
end

result = Model.parse(%w())
result.b? # false
```

If a value type is String, a nilable accessor is also defined. The nilable accessor returns nil if the value is undefined.

```crystal
class Model < Optarg::Model
  string "-s"
end

result = Model.parse(%w())
result.s # raises an error
result.s? # nil
```

If a value has multiple names, multiple accessors are defined.

```crystal
class Model < Optarg::Model
  bool %w(-f --force)
end

result = Model.parse(%w(--force))
result.f? # true
result.force? # true
```

<a name="value_hashes"></a>

### Value Hashes

A value hash is a Hash object that each model instance creates for storing parsed values.

To access the value hashes, call the model instance's `[]` method with a value class.

```crystal
class Model < Optarg::Model
  string "--s1"
  string "--s2"
  bool "--b1"
  bool "--b2"
  array "--a1"
  array "--a2"
  arg "arg1"
  arg "arg2"
  arg_array "args"
end

result = Model.parse(%w(--s1 a --s2 b --b1 --b2 --a1 c --a1 d --a2 e --a2 f g h i j))
result[String] # {"--s1" => "a", "--s2" => "b", "arg1" => "g", "arg2" => "h"}
result[Bool] # {"--b1" => true, "--b2" => true}
result[Array(String)] # {"--a1" => ["c", "d"], "--a2" => ["e", "f"], "args" => ["i", "j"]}
```

If a value has multiple names, only the first name can be used as a hash key.

```crystal
class Model < Optarg::Model
  bool %w(-f --force)
end

result = Model.parse(%w(--force))
result[Bool]["-f"] # true
result[Bool]["--force"] # raises an error
```

### Avoiding Overriding Methods

If a value accessor name is already used in the ancestor classes (Optarg::Model, Reference and Object), the accessor won't be defined and the method won't be overriden.

In this case, you can still access parsed values by value hashes.

```crystal
class Model < Optarg::Model
  string "--class"
end

result = Model.parse(%w(--class foo))
result.class # Model
result[String]["--class"] # "foo"
```

<a name="accessing_nameless_arguments"></a>

## Accessing Nameless Arguments

```crystal
class Model < Optarg::Model
  arg "arg"
end

result = Model.parse(%w(foo bar baz))
result.arg # "foo"
result.nameless_args # ["bar", "baz"]
```

<a name="accessing_unparsed_arguments"></a>

## Accessing Unparsed Arguments

```crystal
class Model < Optarg::Model
  arg "arg", stop: true
end

result = Model.parse(%w(foo bar baz))
result.arg # "foo"
result.unparsed_args # ["bar", "baz"]
```

```crystal
class Model < Optarg::Model
  terminator "--"
end

result = Model.parse(%w(foo -- bar baz))
result.nameless_args # ["foo"]
result.unparsed_args # ["bar", "baz"]
```
