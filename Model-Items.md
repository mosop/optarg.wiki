[WIP]

To model your command-line options and arguments, define model items using the API methods in a model class.

A model item is one of the following:

* [Option](#option)
* [Argument](#argument)
* [Handler](#handler)
* [Terminator](#terminator)

<a name="option"></a>

## Option

An option is a single argument or a set of two arguments in a command line. The first argument of an option is starting with a minus (`-`) sign.

An option is one of the following types:

* String
* Bool
* Array(String)

<a name="argument"></a>

## Argument

An argument is a single argument in a command line and not starting with a minus (`-`) sign.

An argument is one of the following types:

* String

Note: Currently, optarg supports only strings.

<a name="handler"></a>

## Handler

A handler is a special command-line argument for invoking a code block. It is a single argument and starting with a minus (`-`) sign.

<a name="terminator"></a>

## Terminator

A terminator is a special command-line argument for terminating a parser process. It is a single argument and starting with any character.