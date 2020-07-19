# First steps

Let see how to start to use quickly MongODM with default configurations on an Asp.NET Core project running a local MongoDB Server instance.  
You can also find sample projects [here](https://github.com/Etherna/mongodm/tree/master/samples).

## Installation

MongODM is available as a NuGet packages. By default we will use `MongODM.AspNetCore` and `MongODM.Hangfire` for integration respectively with Asp.NET Core and [Hangfire](https://www.hangfire.io/) task runner.

You can install them with Package Manager Console or with your preferred project editor:

```
PM> Install-Package MongODM.AspNetCore
PM> Install-Package MongODM.Hangfire
```

All dependent packages will be included. 

## Configuration

Let's start to configure MongODM inside our solution.

### Models

MongODM is designed for work with Domain Model classes, where entities are represented with an Id, and can have relations with property composition between them. It's good for be used for example with [DDD pattern](https://en.wikipedia.org/wiki/Domain-driven_design).

There are two types of models: `Entity` and `Value object`.  

* `Entity` models must implement `IEntityModel<TKey>` interface (this limitation will be removed [MODM-2](https://etherna.atlassian.net/browse/MODM-2) and can be alterable by methods. It must expose an Id of type `TKey`
* `Value object` models must implement `IModel` interface (also this will be removed) and after construction it become immutable. There will no methods for alter its values, and doesn't have an owned identity. It lives only inside an entity model, or another value model.

Visit this page for a complete list of [[Model restrictions]].

It's currently a good practice to implement these two types as abstract base types, and derive all other models from these.

### Startup

### DbContext