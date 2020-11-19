# MongODM Documentation

MongODM is a project under active development. We are still adding new features and changing interfaces. Documentation could be partial or outdated.

In this documentation are reported only topics directly related to MongODM.

For details about MongoDB and it's C# drivers please see their official [MongoDB C# Driver GitHub page](https://github.com/mongodb/mongo-csharp-driver)

## Index of contents

Usage documentation:

* [[Packages and feeds]]: list of nuget packages and feeds
* [[First steps]]: follow this guide for start with a sample project
* [[Startup configuration]]: how to configure components with Asp.NET Startup class
* [[Model restrictions]]: list of rules to follow creating Domain Models
* [[Model relations]]: how to use model relations and document denormalization
* [[CRUD operations]]: how to use basic operations on DB
* [[Admin dashboard]]: how to configure and use the administration dashboard
* [[Migrations]]: how to handle migrations between document schemes
* [[Database Seeding]]: how to initially populate the database

Custom serializers:

* [[DictionarySerializer]]
* [[EnumerableSerializer]]
* [[ExtendedClassMapSerializer]]
* [[ExtraElementsSerializer]]
* [[GeoPointSerializer]]
* [[HexToBinaryDataSerializer]]
* [[ReadOnlyDictionarySerializer]]
* [[ReferenceSerializer]]
* [[ReferenceSerializerAdapter]]
* [[ReferenceSerializerSwitch]]

Component details:

* [[Collection repository]]
* [[DbCache]]
* [[DbContext]]
* [[DbMaintainer]]
* [[DbMigrationManager]]
* [[DocumentSchemaRegister]]
* [[ExecutionContext]]
* [[GridFS repository]]
* [[ProxyGenerator]]
* [[RepositoryRegister]]
* [[SerializerModifierAccessor]]
* [[TaskRunner]]