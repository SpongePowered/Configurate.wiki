Configurate provides several extensions to improve integration with Kotlin

## General

Some extension functions are provided which overload object indexing. This lets users access nodes with the syntax `parent["path", "to", "child"]`, and even easily set values with `parent["node"] = "hello"`

## `kotlinx.serialization`

While Configurate does not directly provide support for `kotlinx.serialization`, there is a community project at [ItsDoot/configurate-serialization](https://github.com/ItsDoot/configurate-serialization) that can currently deserialize a node into a Kotlin `Serializable` object.

## Flows

With Configurate v4's Publisher API used for file and value watchers, listeners are able to be converted into Kotlin's Flows for better integration with Kotlin's coroutine concurrency.