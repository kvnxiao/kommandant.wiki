# Overview

Welcome to the **kommandant** project wiki!

Here you may find useful information regarding how to use this library.

## Multipurpose and Lightweight

Kommandant is a command framework fit for any project, whether it may be for a command-line app or even for things like a complex chat system (e.g. [Discord](https://github.com/kvnxiao/kommandant-discord)).

Kommandant is also lightweight. The core module of the library requires the bare minimum in terms of dependencies. It requires only an SLF4J logger implementation and Kotlin v1.10 or higher (including `kotlin-stdlib-jre8` and `kotlin-reflect`).

## How it works

### What constitutes a command?

A command is simply a container that holds property information describing itself, and what sort of execution function / method it has. It simply tells the framework how it should be called (the properties of the command), and once called, what logic it will execute and the results it can produce (the execution function and return type). Through the use of generics, a command's execution function can return any value or no value at all.

### Command activation

Commands are activated by combining their prefix and a valid alias. For example, a command with prefix set as `-` and aliases `[ help, h, hlp ]` can be activated by processing one of the three strings: `-help`, or `-h`, or `-hlp`.

### Arguments and subcommands

Arguments can also be passed to the command. For example, processing `-help 123` would run `-help`'s execution function, where `123` is an extra argument also visible to the command as a "context" of the command.

Instead of extra arguments, commands can also have subcommands which when activated, perform different tasks than the main command. For example, if `subtask` was a subcommand of `-help`, calling `-help subtask` would execute `subtask`'s logic, but calling `-subtask` by itself would do nothing. Subcommands can have their own subcommands, too!

## Class Hierarchy

In terms of **classes** and **interfaces**:
* A command is represented by an abstract class `ICommand` implementing `ICommandExecutable`
  * An `ICommand` contains `CommandProperties` which hold information about the command, i.e. a command's activation prefix, its unique name identifier, its description, its usage instructions, and the aliases used to activate it.
  * `ICommandExecutable` is the interface representing a command's executable function or method. It contains a single method `execute` which takes in the following two parameters:
    1. `CommandContext`: A container class which holds information regarding the alias used to activate the command and any additional arguments passed to the command
    2. `vararg optional: Any?` (Kotlin) / `Object... optional` (Java): An optional usage parameter, useful if a command requires other objects or resources to use or modify in order to successfully complete execution. Evidently, after passing in an object's instance into the command, it requires casting. For commands requiring a lot of additional objects passed in as parameters, this can be simplified by creating a command class that extends the abstract `ICommand` class and implementing a new interface similar to `ICommandExecutor` with explicitly stated parameters.

* The `Kommandant` class is the central system of the framework. It is an aggregation that links together the following 3 mechanisms:
  1. A command bank / registry (`ICommandBank` interface), for registering commands to the system.
  2. A command executor / activator (`ICommandExecutor` interface), for executing a command's main function.
  3. A command parser (`ICommandParser` interface), for creating commands outside of the normal way (i.e. constructors, or builder classes), such as creating a command through annotation processing on runtime.

* An `ICommand` can be created in one of three ways:
  1. Through its constructor (least recommended as it's the most verbose)
  2. Through the `CommandBuilder` class
  3. Through the use of `CommandAnn` annotations in an external class targeting methods with the same signature as the  `execute` method from the `ICommandExecutor` interface

* Commands may be added to the registry using `Kommandant#addCommand` on a command or, if using annotations, using `Kommandant#addAnnotatedCommands` on a class or object instance containing the annotations.