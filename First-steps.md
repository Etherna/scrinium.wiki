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

MongODM is designed for work with [Domain Model](https://en.wikipedia.org/wiki/Domain_model) classes, where entities are represented with an Id, and can have relations with property composition between them. It's good for be used for example with [DDD pattern](https://en.wikipedia.org/wiki/Domain-driven_design).

There are two types of models: `Entity` and `Value object`.  

* `Entity` models must implement `IEntityModel<TKey>` interface (this limitation will be removed [MODM-2](https://etherna.atlassian.net/browse/MODM-2)) and can be alterable by methods. It must expose an Id of type `TKey`. `IEntityModel<TKey>` also heritage from `IModel`, that implements a MongoDB required field `ExtraElements` (see [MongoDB C# Driver documentation](https://mongodb.github.io/mongo-csharp-driver/2.0/reference/bson/mapping/#supporting-extra-elements))
* `Value object` models must implement only `IModel` interface (also this will be removed) and after construction it become immutable. There will no methods for alter its values, and doesn't own an identity. It lives only inside an entity model, or another value model.

Visit this page for a complete list of [[Model restrictions]].

It's currently a good practice to implement these two types as abstract base types, and derive all other models from these. So lets add these two classes to our domain:

```csharp
public abstract class ModelBase : IModel
{
    public virtual IDictionary<string, object> ExtraElements { get; protected set; }
}
```

```csharp
public abstract class EntityModelBase<TKey> : ModelBase, IEntityModel<TKey>
{
    protected EntityModelBase()
    {
        CreationDateTime = DateTime.Now;
    }

    public virtual TKey Id { get; protected set; }
    public virtual DateTime CreationDateTime { get; protected set; }

    public virtual void DisposeForDelete() { }
}
```
`ModelBase` is a relative simple class. It implements `IModel` with its required property `IDictionary<string, object> ExtraElements`, and it's declared as abstract because its only base for other models, but already here we can note 2 important things:

* Every property and methods in our models have to be declared `virtual`. This because MongODM make use of [Proxy pattern](https://en.wikipedia.org/wiki/Proxy_pattern) implemented with [Castle.Core](http://www.castleproject.org/) for perform several actions.
* Every property that have to be writable by serializer must have a setter, but it can be also non pubblic. Currently only `protected` and `public` declarations are supported, but in future also `private` will be available [MODM-23](https://etherna.atlassian.net/browse/MODM-23)

`EntityModelBase<TKey>` instead exposes more things. 

### Startup

### DbContext