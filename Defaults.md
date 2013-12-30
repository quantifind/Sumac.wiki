With `FieldArgs`, sumac will only set the fields from the arguments if they are specified on the command line, this means that if nothing is specified, the field will hold the value assigned to it before the call to `parse` (usually, the value set at construction time).

```scala
class MyArgs extends FieldArgs {
  var willDefault: Int = 0
  var fillMe: String = _
}

val args = new MyArgs

args.parse(Array[String]("--fillMe", "test"))

assert(args.willDefault == 0)
assert(args.fillMe == "test")
```

Often, hard coding a default in the source is a bad idea. The first solution is to use the `@Required` [[Validation]] annotation, sumac will enforce that the argument is specified on the command line, thus always ignoring the value provided before the parse command is provided.

# Defaults in Typesafe Config files

Sumac also provides a mixin trait `ConfigArgs` that will automatically load the default values from a config file using the [Typesafe Config Library](http://typesafehub.github.io/config/). 

```scala
class MyArgs extends FieldArgs with ConfigArgs {
  override val configPrefix = "com.example.config"

  var arg1: Option[Duration] = None
}
```

When using `ConfigArgs` as a mixin, you have to specify a `configPrefix` that will be appended to the arguments name to search for a default value in the config files. In the previous example, the default will be loaded from the config key: `com.example.config.arg1`.

## Config File Loading

The default behaviour is to use the library `ConfigFactory.load()` to load the config files where to search for the defaults; from config doc (first-listed are higher priority):

> 1. system properties
> 2. application.conf (all resources on classpath with this name)
> 3. application.json (all resources on classpath with this name)
> 4. application.properties (all resources on classpath with this name)
> 5. reference.conf (all resources on classpath with this name)
> The idea is that libraries and frameworks should ship with a reference.conf in their jar. Applications should provide an application.conf

## Default priority & validation

* code defaults are lowest priority;
* when using `ConfigArgs`, the defaults will be loaded from the config file and ignored if a value is provided on the command line;
* when using multiple default mixins, the defaults are applied in order of the mixins;
* validation happens after all defaults have been applied