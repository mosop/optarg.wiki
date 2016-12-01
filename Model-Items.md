[WIP]

A model has model items. A model item is one of the following:

* [Option](#option)
* [Argument](#argument)
* [Handler](#handler)
* [Terminator](#terminator)

<a name="option"></a>

## Option

An option is a single word or a set of two words in a command line. The first word of an option is starting with a minus (`-`) sign.

An option is one of the following types:

* String
* Bool
* Array(String)

<a name="argument"></a>

## Argument

An argument is a single word in a command line and not starting with a minus (`-`) sign.

An argument is one of the following types:

* String

Note: Currently, optarg supports only strings.

<a name="handler"></a>

## Handler

A handler is a special option for invoking a code block. It is a single word and starting with a minus (`-`) sign.

<a name="terminator"></a>

## Terminator

A terminator is a special argument for terminating a parser process. It is a single word with any characters.