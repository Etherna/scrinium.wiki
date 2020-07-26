Let see how to start to use MongODM with default configurations on an Asp.NET Core project running a local MongoDB Server instance.  
You can also find a copy of this sample project [here](https://github.com/Etherna/mongodm/tree/dev/samples).

## Installation

As first thing we have to create a new Asp.Net Core project. We will choose the template "Web Application" with support for Razor Pages. From here we can start to work on our application.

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

`EntityModelBase<TKey>` instead exposes more things. At first it implements `IEntityModel<TKey>` which heritage `IModel`, so we can directly heritage from `ModelBase` for avoid to repeat `ExtraElements` declaration.  
Moreover this class exposes two ne properties: `TKey Id { get; protected set; }` and `DateTime CreationDateTime { get; protected set; }`. Both of them are virtual and have protected setters. Id is of generic type `TKey`, so each entity model will be able to use the preferred type. `CreationDateTime` is instantiated with current date/time in constructor, but `Id` isn't. In fact, Id will be automatically set by MongoDB drivers when model will be created as a document in db, if a value hasn't been set. It's used reflection in this operation, so also not public setter is fine.  
The method `void DisposeForDelete() { }` is invoked whenever the model is required for deletion from db, and its references have to be removed from other objects that still remain, but will be probably removed in future releases for be replaced with an easier an autonomous way. It can be empty here.

At this point, we can start to create effective domain models. I love cats, so in this sample we will implement a really simple archive of cats.

```csharp
public class Cat : EntityModelBase<string>
{
    public Cat(string name, DateTime birthday)
    {
        Name = name;
        Birthday = birthday;
    }
    protected Cat() { }

    public virtual int Age => (int)((DateTime.Now - Birthday).TotalDays / 365);
    public virtual DateTime Birthday { get; protected set; }
    public virtual string Name { get; protected set; }
}
```

Our `Cat` class heritage from `EntityModelBase<string>` specific so to have a `string Id`. After this, a `public` constructor take a name and a birthday date for create a consistence new instance of a Cat, but a `protected` empty constructor is also declared. This is needed because when serializator will try to read the model from a document, it also will need a way for create a new `Cat` instance able to be filled with retrieved data. The empty constructor gives this way.  
`Birthday` and `Name` properties don't have nothing of special, but `Age` property is missing of a setter. Because of this, by default serializer will ignore to report it on serialized documents.

For this very easy sample, our domain models are completed.

### DbContext

The database context is a provider of repositories that administrate data management around a domain defined boundary. Each repository works directly only with Entity models, so every CRUD operation can be performed with models owning an Id.

Each database context has to heritage from `DbContext` abstract class, which implement the `IDbContext` interface. Naming of database context is arbitrary to application, but is advised that it describes the domain boundary. Using of an interface exposing the domain repositories is not mandatory, but also this advised for be used with Dependency Injection systems, and MongODM support this.

So let's add interface and class implementing our database context, describing domain boundary of our sample application:

```csharp
public interface ISampleDbContext : IDbContext
{
    ICollectionRepository<Cat, string> Cats { get; }
}
```

```csharp
public class SampleDbContext : DbContext, ISampleDbContext
{
    public SampleDbContext(
        IDbDependencies dependencies,
        DbContextOptions<SampleDbContext> options)
        : base(dependencies, options)
    { }

    public ICollectionRepository<Cat, string> Cats { get; } = new CollectionRepository<Cat, string>("cats");

    protected override IEnumerable<IModelMapsCollector> ModelMapsCollectors { get; }
}
```

The interface `ISampleDbContext` heritages from `IDbContext`, so injecting it we will have directly access to methods implemented by db context. It exposes also the property `ICollectionRepository<Cat, string> Cats { get; }`. It is a [[Collection repository]] for the model type `Cat`, which implements a `string` Id. It is a collection of cats, so it's named `Cats`, and is readonly.

The class `SampleDbContext` heritages from `DbContext` and implements `ISampleDbContext`. The constructor takes two arguments:

* `IDbDependencies dependencies` inject all the required dependencies for `DbContext`. They are injected for be compliant to Dependency Injection pattern requirements, but they are also grouped into this type for avoid to have a long list of passed arguments
* `DbContextOptions<SampleDbContext> options` are the options for the database context. They are optional here, but have to be passed to the base constructor. Injecting it we can take advantage of the dependency injection system and group all configuration on Startup file, but it is not mandatory. The generic type has the same type of the database context class, and it's used for differentiate different options for different contexts.

The collection repository here is instantiate with `new CollectionRepository<Cat, string>("cats")`, which take the name of the collection on db as parameter, or an instance of `CollectionRepositoryOptions<TModel>` with more options.

The overridden property `IEnumerable<IModelMapsCollector> ModelMapsCollectors { get; }` is necessary, and will enumerate all our model maps collectors that have to be registered, and that will describe how data will have to be serialized in documents. Keep it uninitialized for now.

### Model mapping

Now we are going to create our first model map. Model maps are descriptors used by serializators for understand how a model has to be treated when it has to be wrote or read on documents.

MongODM uses the serialization system provided by the official MongoDB's C# drivers, so it does an estense use of model mapping ([class mapping](https://mongodb.github.io/mongo-csharp-driver/2.0/reference/bson/mapping/) in MongoDB's jargon). Each model has to register a base model map, and this model map is handled with specific serializers implementing MongODM's features. Luckily, these kind of registrations are managed by MongODM, what we have to do is to create a `ModelMapsCollector` for each model type (or logical group of types), and inside of them we will define how to serialize the full model, and optionally all it's summary versions used for denormalization references.

Is not mandatory to have different model maps collectors, but this can help to keep model map definitions organized. Let's add these classes to our project:

```csharp
class ModelBaseMap : IModelMapsCollector
{
    public void Register(IDbContext dbContext)
    {
        dbContext.DocumentSchemaRegister.RegisterModelSchema<ModelBase>("1.0.0");

        dbContext.DocumentSchemaRegister.RegisterModelSchema<EntityModelBase<string>>("1.0.0",
            modelMap =>
            {
                modelMap.AutoMap();

                modelMap.IdMemberMap.SetSerializer(new StringSerializer(BsonType.ObjectId))
                                    .SetIdGenerator(new StringObjectIdGenerator());
            });
    }
}
```

```csharp
class CatMap : IModelMapsCollector
{
    public void Register(IDbContext dbContext)
    {
        dbContext.DocumentSchemaRegister.RegisterModelSchema<Cat>("1.0.0");
    }
}
```

The class `ModelBaseMap` contains model maps for `ModelBase` and `EntityModelBase<string>`. These two types are in fact the base models of `Cat`. `IModelMapsCollector` require implementation for method `void Register(IDbContext dbContext)`, here are registered our models maps. The parameter `dbContext`is relative to current dbContext where we are going to register maps, and can be useful for access to different dependencies during registrations.

Registration has to be done with `DocumentSchemaRegister`, it is a transient instance of a register containing all schemes used into the current database context. We have to invoke the `RegisterModelSchema<TModel>()` method. The generic argument describes the type that we are going to register.

The first (or only) parameter is the first application version (expressed in [Semantic Versioning](https://semver.org/)) that support that schema. This is important because the current application version is saved within the document, so reading it we can reach the correct model mapping knowing how model data is currently serialized into the document. And this avoids to have to align all documents to current schema (Yippee, one big point for documental!). Here is reported `"1.0.0"` because we are assuming that our sample application will have this default assembly version.

The second and optional parameter is the definition of the model map. Currently it's used the MongoDB's `BsonClassMap` implementation, in future probably will be provided a custom one. If a model map is not configured, by default it's created one with the only invocation of `modelMap.AutoMap();`. For more information on how to use `BsonClassMap`, we link here the [official documentation](https://mongodb.github.io/mongo-csharp-driver/2.0/reference/bson/mapping/) about it.

On the second collector `CatMap` we are simply mapping the model `Cat` using the default `AutoMap()` method provided by `BsonClassMap`.

Now we can go back to our dbContext and update the property `ModelMapsCollectors` as follows:

```csharp
protected override IEnumerable<IModelMapsCollector> ModelMapsCollectors =>
    new IModelMapsCollector[]
    {
        new ModelBaseMap(),
        new CatMap()
    };
```

### Startup

Now it's time to register MongODM components into our project. By design MongoDB's components are very decoupled, an advantage of this is that they are interchangeable with others provided by users, but a disadvantage is that we have to configure each one of them. Probably in future this will be simplified ([MODM-54](https://etherna.atlassian.net/browse/MODM-54)).

In our `Startup` class we have the method `ConfigureServices(IServiceCollection services)` where we can register components to the dependency injection system.

Let's start configuring Hangfire, the asynchronous task manager, with its storage layer set to MongoDB with the library `Hangfire.Mongo`. We refer to respective documentations for details on how to configure them: [Hangfire docs](https://docs.hangfire.io/en/latest/), [Hangfire.Mongo docs](https://github.com/sergeyzwezdin/Hangfire.Mongo).

For configuring Hangfire with Asp.Net Core we have also to add the package [Hangfire.AspNetCore](https://www.nuget.org/packages/Hangfire.AspNetCore/) to our project. After have done this, add this code to the configuration method:

```csharp
services.AddHangfire(options =>
{
    options.UseMongoStorage("mongodb://localhost/localHangfireDb", new MongoStorageOptions
    {
        MigrationOptions = new MongoMigrationOptions
        {
            MigrationStrategy = new MigrateMongoMigrationStrategy(),
            BackupStrategy = new CollectionMongoBackupStrategy()
        }
    });
});
```

After have configured Hangfire, we can configure MongODM adding this code to the same method:

```csharp
services.UseMongODM<HangfireTaskRunner, ModelBase>()
    .AddDbContext<ISampleDbContext, SampleDbContext>();
```

Here we are using cascade configuration for set our MongODM environment. With `UseMongODM` we are configuring global settings. First generic parameter pass the type of the async task runner to use. We are using Hangfire, so we have to pass the imported `HangfireTaskRunner` type. The second parameter our lowest model base type. It's needed because of this [CSHARP-3154](https://jira.mongodb.org/browse/CSHARP-3154).

The method `AddDbContext<ISampleDbContext, SampleDbContext>()` instead register our database context and its interface into the dependency injection system. Currently only one database contexts are supported at time ([MODM-18](https://etherna.atlassian.net/browse/MODM-18)), but in future we will be able to configure more.

## Usage

We have configured now our MongODM environment. We can start to develop a simple application with it. From our Asp.Net Core application template, go to replace the view file `Index.cshtml` with this:

```html
@page
@model IndexModel
@{
    ViewData["Title"] = "Home page";
}

<div class="row">
    <div class="col-md-4">
        <form method="post">
            <div class="form-group">
                <label asp-for="Input.Name"></label>
                <input asp-for="Input.Name" class="form-control" />
                <span asp-validation-for="Input.Name" class="text-danger"></span>
            </div>
            <div class="form-group">
                <label asp-for="Input.Birthday"></label>
                <input asp-for="Input.Birthday" class="form-control" />
                <span asp-validation-for="Input.Birthday" class="text-danger"></span>
            </div>
            <div class="form-group">
                <button type="submit" class="btn btn-primary">Add cat</button>
            </div>
        </form>
    </div>

    <div class="col-md-6 col-md-offset-2">
        <section>
            <h4>List of cats</h4>
            <form method="post">
                <div>
                    @foreach (var cat in Model.Cats)
                    {
                        <p>
                            <label asp-for="@cat.Name"></label>
                            <input asp-for="@cat.Name" disabled />
                            <label asp-for="@cat.Birthday"></label>
                            <input asp-for="@cat.Birthday" type="date" disabled />
                            <button type="submit" class="btn btn-link" asp-page-handler="Remove" asp-route-id="@cat.Id">X</button>
                        </p>
                    }
                </div>
            </form>
        </section>
    </div>
</div>
```

and the `IndexModel` class in `Index.cshtml.cs` with this:

```csharp
public class IndexModel : PageModel
{
    // Models.
    public class InputModel
    {
        [Required]
        [DataType(DataType.Date)]
        public DateTime Birthday { get; set; }

        [Required]
        public string Name { get; set; }
    }

    // Fields.
    private readonly ISampleDbContext sampleDbContext;

    // Constructor.
    public IndexModel(ISampleDbContext sampleDbContext)
    {
        this.sampleDbContext = sampleDbContext;
    }

    // Properties.
    public List<Cat> Cats { get; } = new List<Cat>();

    [BindProperty]
    public InputModel Input { get; set; }

    // Methods.
    public async Task<IActionResult> OnGetAsync()
    {
        await LoadCats();
        return Page();
    }

    public async Task<IActionResult> OnPostAsync()
    {
        await LoadCats();

        if (!ModelState.IsValid)
            return Page();

        var cat = new Cat(Input.Name, Input.Birthday);
        await sampleDbContext.Cats.CreateAsync(cat);

        return RedirectToPage();
    }

    public async Task<IActionResult> OnPostRemoveAsync(string id)
    {
        await sampleDbContext.Cats.DeleteAsync(id);

        return RedirectToPage();
    }

    // Private helpers.
    private async Task LoadCats()
    {
        var cats = await sampleDbContext.Cats.QueryElementsAsync(elements =>
            elements.ToListAsync());

        Cats.AddRange(cats);
    }
}
```

Here we will not concentrate on how Asp.Net Core pages works, let see how MongODM is involved.

From `IndexModel` constructor we are injecting an `ISampleDbContext sampleDbContext` instance. This is configured by a singleton in our application. So the constructor saves it as a field.

From methods `OnGetAsync()` and `OnPostAsync()` the method `LoadCatsAsync()`. This uses our database context for access to `Cats` repository, and run a LINQ query on repository elements, ending with `ToListAsync()`. This will return asynchronously all the cats on db. Our cats from database are so added to the `Cats` list outgoing to the view.

On method `OnPostAsync()` we can also see how to create a new entity. We simply are going to create a `new Cat(Input.Name, Input.Birthday)` instance, and this is passed to `CreateAsync(cat)` method on `Cats` repository.

The last method `OnPostRemoveAsync(string id)` is even simpler, because we have only to invoke method `DeleteAsync(id)` from the repository.

This was simply an "Hello world" on how to start to work with MongODM. Source code is available in repository, and this is the final result:

[[img/first-steps/result.png]]