[WIP]

To model your command-line options and arguments, define model items using the API methods in a model class.

A model item is one of the following:

* [Option](#option)
* [Argument](#argument)
* [Handler](#handler)
* [Terminator](#terminator)

<a name="option"></a>

## Option

An option is a single word or a set of multiple words. The first word of an option is starting with a minus (`-`) sign.

An option is one of the following types:

* string
* boolean
* array of string

<a name="argument"></a>

## Argument

An argument is a single word and not starting with a minus (`-`) sign.

An argument is one of the following types:

* string

Note: Currently, optarg supports only strings.

<a name="handler"></a>

## Handler

A handler is a specical command-line option. It is a single word and starting with a minus (`-`) sign.

<a name="terminator"></a>

## Terminator

A terminator is a special command-line option. It is a single word and starting with any characters.