# Simplest Java Example

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Introduction](#introduction)
- [Object that does not require @Module](#object-that-does-not-require-module)
- [Object that requires @Module](#object-that-requires-module)
- [Summary](#summary)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


# Introduction

This is the most basic example of using Dagger 2 without component dependencies, subcomponents,
complex modules, or custom scopes. The main Dagger 2 features used are:

- `@Component`.
- `@Inject`.
- `@Module` and `@Provider`.

There's a `Log` interface that is that allows a message to be logged. And an implementation of this
interface `ConsoleLogger` that just dumps it to the console. The goal is to leave creation of
objects to Dagger 2 (along w/ providing a concrete implementation of the `Log` interface).

Dagger 2 will be providing this application w/ 2 objects:
1. `Main` object.
1. `Log` object.

Here are the basic classes.

```java
interface Log {
    void log(String msg);
}
```

```java
class ConsoleLogger implements Log {
    @Override
    public void log(String msg) {
        System.out.println(msg);
    }
}
```

Here's a link to the
[repo](https://github.com/nazmulidris/dagger2/tree/master/java/src/main/java/example0).

# Object that does not require @Module

Let's look at the simplest case first. We don't want to create a new `Main` object using 
`new Main()` in the `main()` method of the `Main` class. We want Dagger 2 to generate this, since
the whole point of dependency injection is not having to use `new`.

There's only one `Main` class, there's no interface that has to be implemented by this class. So it
is pretty straightforward to tell Dagger 2 to create this object and expose it as a dependency.

```java
    @Inject
    Main() {}
```

The way in which to do this is to annotate the no arg constructor of `Main` with `@Inject`. This
tells Dagger 2 that it should create an instance of this class when it's needed by any of the
objects in the object graph that it generates.

This requires the creation of a `@Component` since that's the entry point for Dagger 2 to start
creating all the objects that are required by the application. This is what the interface looks
like.

```java
@Component
@Singleton
interface LogComponent {
    Main providesMain();
}
```

Please note that it's called in the `main()` method of the `Main` class. So we don't actually create
an instance of `Main`. It's done for us by Dagger 2.

```java
    public static void main(String[] args) {
        DaggerLogComponent.builder().build().providesMain().run();
    }
```

How did this work? Dagger 2 knows how it can create a `Main` class, since the no-arg constructor
annotated w/ `@Inject` in `Main` is a way to tell Dagger 2 that when it needs to, it can use this
constructor to create an instance. The `@Singleton` annotation on the component also ensures that it
keeps this instance around for the lifetime of this component (once the instance has been created).

By using `@Inject` you can bypass the need to create a `@Module` and have a `@Provide` annotated
method, which is what is usually required. Dagger 2 is smart enough to figure out that for this
simple class (that it doesn't have to worry about mapping to some interface) it can just create
a singleton if needed and pass it around the object graph of dependencies.

The situation will get more complex when we have to deal with generating a `Log` implementation
object and make it available to the object graph.

# Object that requires @Module

The key difference between providing a `Main` object and a `Log` object is that `Log` is an
interface, and many different implementations may be available for this interface, and Dagger 2
doesn't know (without being told) how to provide the desired implementation for this interface.

This is where `@Module` and `@Provides` come into play.

So we add some more complexity to our component.

```java
@Component(modules = {LogModule.class})
@Singleton
interface LogComponent {

    Main providesMain();
}

@Module
class LogModule {

    @Provides
    @Singleton
    Log providesLogger(ConsoleLogger logger) {
        return logger;
    }
}
```

Note that the `providesLog()` method is declared, but an object is **NOT** created here! We could
simply do the following in this method and it would work.

```java
    Log providesLogger() {
        return new ConsoleLogger();
    }
```

However, by adding a parameter to this `providesLog()` method, we are telling Dagger 2 to figure
out how to get an **instance** of `ConsoleLogger` on its own, but then return it **as** a 
`Log` interface. That's pretty slick!

In order to make this happen, we have to make the `ConsoleLogger` class more complex though.

```java
@Singleton
class ConsoleLogger implements Log {

    @Inject
    ConsoleLogger(){}

    @Override
    public void log(String msg) {
        System.out.println(msg);
    }
}
```

By simply adding a no-arg constructor and marking it w/ `@Inject` we are able to tell Dagger 2
how to provide an instance of `ConsoleLogger` that it can provide! How awesome is that!

Also note that the `@Singleton` annotation is applied to the class and not the method, since we
are using a `@Inject`. If we were using a provider and module then the `@Singleton` annotation
would not be at the class level; this is only for `@Inject`.

Finally we have to change the `Main` class so that it knows how to work w/ the `LogModule` that
we just added.

```java
class Main {

    public static void main(String[] args) {
        DaggerLogComponent.builder().build().providesMain().run();
    }

    @Inject
    Main() {}

    @Inject
    Log logger;

    public void run() {
        logger.log("Hello world!!! Simple Dagger");
    }

}
```

# Summary

There you have it! This is the simplest way in which you can use Dagger 2. 

1. It was super easy to make `Main` objects w/ a no arg constructor that's annotated w/ `@Inject`.
But it was harder when we have an interface that may be implemented by many different classes, and
so a provider and module was needed to tell Dagger 2 how to bind an implementation to the interface.

1. However it was not necessary to tell Dagger 2 how to explicitly create an instance of the class
implementing the interface (this was achieved w/ `@Inject` annotation again, on the no arg
constructor of the implementation class). 

1. The Module and Provider method simply was a way to Dagger 2 how to make that association or
binding between the implementation of our choice and the interface.