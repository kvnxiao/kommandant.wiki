# Overview

The core module of this library, **kommandant-core**, provides the essentials to create, manange, and execute your commands.

## Functionality

### Lightweight

The core module of the library requires the bare minimum in terms of dependencies to make it as lightweight as possible. It requires only a SLF4J logger implementation and Kotlin v1.10 or higher (including `kotlin-stdlib-jre8` and `kotlin-reflect`).

## How it works


### What constitutes a command?
A command is simply a container holding information about how it can be executed and what its execution function or method is. A command's execution function can either return no value, or possibly return a value once executed (generic type *T*).

Commands are processed for and activated by combining its prefix activator and a valid alias. For example, a command with prefix set as `-` and aliases `[ help, h, hlp ]` can be activated by providing the strings: `-help`, or `-h`, or `-hlp`. Extra arguments can be also passed to the command, for example `-help 123` where `123` is an extra argument visible to the command.

Instead of extra arguments, commands can also have subcommands which when activated, perform different tasks than the main command. For example, if `task` was a subcommand of `-help`, calling `-help task` would execute `task`, but calling `-task` by itself would do nothing.

In terms of **classes** and **interfaces**:
* A command is represented by an abstract class `ICommand` implementing `ICommandExecutable`
  * An `ICommand` contains `CommandProperties` which hold information about the command, i.e. a command's activation prefix, its unique name identifier, its description, its usage instructions, and the aliases used to activate it.
  * `ICommandExecutable` is the interface representing a command's executable function or method. It contains a single method `execute` which takes in the following two parameters:
    1. `CommandContext`: A container class which holds information regarding the alias used to activate the command and any additional arguments passed to the command
    2. `vararg optional: Any?` (Kotlin) / `Object... optional` (Java): An optional usage parameter, useful if a command requires other objects or resources to use or modify in order to successfully complete execution. Evidently, after passing in an object's instance into the command, it requires casting. For commands requiring a lot of additional objects passed in as parameters, this can be simplified by creating a command class that extends the abstract `ICommand` class and implementing a new interface similar to `ICommandExecutor` with explicitly stated parameters.

The `Kommandant` class is the central system of the framework. It is an aggregation that links together the following 3 mechanisms:
  1. A command bank / registry (`ICommandBank` interface), for registering commands to the system.
  2. A command executor / activator (`ICommandExecutor` interface), for executing a command's main function.
  3. A command parser (`ICommandParser` interface), for creating commands outside of the normal way (i.e. constructors, or builder classes), such as creating a command through annotation processing on runtime.

An `ICommand` can be created in one of three ways:
  1. Through its constructor (least recommended as it's the most verbose)
  2. Through the `CommandBuilder` class
  3. Through the use of `CommandAnn` annotations in an external class targeting methods with the same signature as the  `execute` method from the `ICommandExecutor` interface

Commands may be added to the registry using `Kommandant#addCommand` on a command or, if using annotations, using `Kommandant#addAnnotatedCommands` on a class or object instance containing said annotations.

## Creating, registering, and activating commands

For **Java**, and **more examples** in Kotlin _and_ Java, please go to the [Command creation & execution](https://github.com/kvnxiao/kommandant/wiki/Command-creation-&-execution) wiki page.

Registering and activating commands requires an instance of the `Kommandant` class:

```kotlin
val kommandant = Kommandant()
```

A simple command in Kotlin which returns a string value can be defined and added to the command bank immediately like so (using a builder):
```kotlin
kommandant.addCommand(CommandBuilder<String>("kotlintest").withPrefix("-").withAliases("printargs").build(execute {
    context, opt ->
    if (context.hasArgs()) {
        context.args!!
    } else {
        "No arguments provided."
    }
}))
```

All commands require a `uniqueName` identifier string when registering in the bank, and no two commands may have the same unique name. Additionally, a command will fail to add if its prefix and aliases clashes with that of another command's.

This command has a `uniqueName` of `"kotlintest"` and uses the prefix `-` with the alias `printargs`. This command can be executed by providing a single string input to `Kommandant#process`:

```kotlin
val result1 = kommandant.process<String>("-printargs")
// result1.success == true, meaning the command was successfully found in the command bank and activated.
println(result1.result!!) // will print "No arguments provided."

val result2 = kommandant.process<String>("-printargs abc123 hello world!")
// result2.success == true, meaning the command was successfully found in the command bank and activated.
println(result2.result!!) // will print "abc123 hello world!"
```

## Subcommands

Subcommands are specific arguments of parent command with its own execution logic. Rather than using conditional logic on a command's arguments, subcommands may be added instead to perform a specific task. For example, a command `-printargs` may have a subcommand `countspaces` which counts the number of spaces in the following arguments provided after the subcommand. By default, if a subcommand is called, all of its parent command functions are suppressed, but this can be changed to enable both the parent and subcommand executing at once by setting the command property `execWithSubCommands` to `true`.

```kotlin
kommandant.addCommand(CommandBuilder<String>("kotlintest").withPrefix("-").withAliases("printargs").build(execute {
    context, opt ->
    if (context.hasArgs()) {
        context.args!!
    } else {
        "No arguments provided."
    }
}).addSubcommand(CommandBuilder<Int>("kotlintest_countspaces").withAliases("countspaces").build(execute {
    context, opt ->
    if (context.hasArgs()) {
        context.args!!.count({ it == ' ' })  // count number of spaces in the provided arguments
    } else {
        0
    }
}))

val mainResult = kommandant.process<String>("-printargs abc123 hello world!")
println(mainResult.result!!) // will print "abc123 hello world!"
val subResult = kommandant.process<Int>("-printargs countspaces abc123 hello world!")
println(subResult.result!!) // will print 2

```



## Examples



### A "Hello World" Example with User Input

This hello world example registers a simple void / Unit return type command and prints out "Hello world!" every time it is activated:

```kotlin
import com.github.kvnxiao.kommandant.Kommandant
import com.github.kvnxiao.kommandant.command.CommandBuilder
import com.github.kvnxiao.kommandant.command.CommandBuilder.Companion.execute

fun main(args: Array<String>) {
    val kommandant = Kommandant()

    kommandant.addCommand(CommandBuilder<Unit>("hello_world")
            .withPrefix("-")
            .withAliases("hello", "print")
            .build(execute {
        context, opt ->
        println("Hello world!")
    }))

    while (true) {
        println("Please enter your input:")
        kommandant.process<Any?>(readLine()!!)
    }

}
```

Output:
```
Please enter your input:
-hello
Hello world!
Please enter your input:
-print
Hello world!

...
```