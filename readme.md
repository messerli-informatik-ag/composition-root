# Composition Root

![Build](https://github.com/messerli-informatik-ag/composition-root/workflows/Build/badge.svg)
[![NuGet](https://img.shields.io/nuget/v/Messerli.CompositionRoot.svg)](https://www.nuget.org/packages/Messerli.CompositionRoot/)

A small class library for composing an [Autofac](https://autofac.org/) composition root from modules.

## What is it for?

The [composition root](https://blog.ploeh.dk/2011/07/28/CompositionRoot/) is the single place in an application where the object graph is wired together. With Autofac, that wiring is usually split into modules, one per feature or assembly.

This library provides two fluent builders on top of Autofac:

- `CompositionRootBuilder` assembles the application's `IContainer` from modules.
- `ModuleBuilder` creates an Autofac `IModule` on the fly, without writing a `Module` subclass. This is mainly useful in tests, where you want to add or replace a few registrations (for example with mocks) on top of the production modules.

## Installation

```sh
dotnet add package Messerli.CompositionRoot
```

The package targets .NET 9, .NET 8, .NET Standard 2.1 and .NET Standard 2.0, and works with Autofac 5.1.2 up to (but not including) 9.

## Usage

### Building the composition root

Define your registrations in ordinary Autofac modules:

```csharp
using Autofac;

internal sealed class GreetingModule : Module
{
    protected override void Load(ContainerBuilder builder)
    {
        builder.RegisterType<ConsoleGreeter>().As<IGreeter>();
    }
}
```

Then compose them into a container at the entry point of your application:

```csharp
using Autofac;
using Messerli.CompositionRoot;

using var container = new CompositionRootBuilder()
    .RegisterModule<GreetingModule>()            // module with a parameterless constructor
    .RegisterModule(new StorageModule(settings)) // module instance
    .Build();

var greeter = container.Resolve<IGreeter>();
greeter.Greet("World");
```

`Build()` returns a regular Autofac `IContainer`, so everything you know from Autofac keeps working.

If you need something the builder does not expose, `Configure` gives you direct access to the underlying `ContainerBuilder`:

```csharp
using var container = new CompositionRootBuilder()
    .RegisterModule<GreetingModule>()
    .Configure(builder => builder.RegisterType<Clock>().As<IClock>().SingleInstance())
    .Build();
```

### Building a module without a class

`ModuleBuilder` collects registrations and turns them into an `IModule`:

```csharp
using Autofac;
using Messerli.CompositionRoot;

var module = new ModuleBuilder()
    .RegisterModule<GreetingModule>()                             // include another module
    .RegisterInstance(new Settings("example"))                    // register an existing instance
    .Register(builder => builder.RegisterType<Clock>().As<IClock>()) // any Autofac registration
    .Build();
```

A typical use is overriding production registrations in a test. Autofac resolves the last registration of a service, so register the test module after the production ones:

```csharp
var testModule = new ModuleBuilder()
    .Register(builder => builder.RegisterInstance(new FakeGreeter()).As<IGreeter>())
    .Build();

using var container = new CompositionRootBuilder()
    .RegisterModule<GreetingModule>()
    .RegisterModule(testModule)
    .Build();

Assert.IsType<FakeGreeter>(container.Resolve<IGreeter>());
```

Two things to keep in mind:

- `ModuleBuilder` is immutable. Every method returns a new builder, so use the return value (chain the calls or reassign the variable).
- `RegisterInstance<T>(instance)` registers the instance as its own type `T`. To expose it under an interface, either pass the interface as the type argument (`RegisterInstance<IGreeter>(new FakeGreeter())`) or use `Register` as shown above.

## Changelog

See [changelog.md](changelog.md).
