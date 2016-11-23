[WIP]

## Model Basics

The model is a main concept in optarg. Models are used for defining command-line options and arguments. A model is just a Crystal class and inherits the `Optarg::Model` class.

```crystal
class Model < Optarg::Model
end
```

To define options, call the API methods inside a class extending `Optarg::Model`.

```crystal
class Model < Optarg::Model
  string "-s"
end
```

To parse a command line, call `Optarg::Model.parse`.

```crystal
class Model < Optarg::Model
  string "-s"
end

result = Model.parse(%w(-s hello))
```

To access parsed values, use value accessors or value containers.

```crystal
class Model < Optarg::Model
  string "-s"
end

result = Model.parse(%w(-s hello))
result.s # => hello
result.options[String]["-s"] # => hellp 
```