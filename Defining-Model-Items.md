To model your command-line options and arguments, define model items using the following API methods:

* [string](#string)
* [bool](#bool)
* [array](#array)
* [arg](#arg)
* [arg_array](#arg_array)
* [on](#on)
* [terminator](#terminator)

<a name="string"></a>
## string

Defines an option whose the String type. 

```crystal
class Model < Optarg::Model
  string "-s"
end

Model.parse(%w(-s foo)).s # "foo"
```

<a name="bool"></a>
## bool

Defines an option whose the Bool type. 

```crystal
class Model < Optarg::Model
  bool "-b"
end

Model.parse(%w(-b)).b? # true
```

<a name="array"></a>
## array

Defines an option whose the Array(String) type. 

```crystal
class Model < Optarg::Model
  array "-a"
end

Model.parse(%w(-a foo -a bar -a baz)).a # ["foo", "bar", "baz"]
```

<a name="arg"></a>
## arg

Defines an named argument whose the String type. 

```crystal
class Model < Optarg::Model
  arg "arg"
end

Model.parse(%w(foo)).arg # "foo"
```

<a name="arg_array"></a>
## arg_array

Defines an named argument whose the Array(String) type.

```crystal
class Model < Optarg::Model
  arg_array "arg"
end

Model.parse(%w(foo bar baz)).arg # ["foo", "bar", "baz"]
```

<a name="handler"></a>
## handler

Defines a handler.

```crystal
class Model < Optarg::Model
  handler("-h") { raise "-h!" }
end

Model.parse(%w(-h)) # raises "-h!"
```

<a name="terminator"></a>
## terminator

Defines a terminator.

```crystal
class Model < Optarg::Model
  terminator "--"
end

result = Model.parse(%w(foo -- bar))
result.parsed_args # ["foo"]
result.unparsed_args # ["bar"]
```
