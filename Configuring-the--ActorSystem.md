# Setting up the ActorSystem
There are several ways to setup the system.

## Running both Client and Cluster in the same process
Sometimes you just have the need to spin up an integration environment. The Playground configurator will configure the `ActorSystem` to have some default configuration.

```cs
var system = ActorSystem.Configure()
    .Playground()
    .Register(Assembly.GetExecutingAssembly())
    .Done();
```

## Configuring your application as a Client
To configure your application as only the client, you can configure the runtime as follows:
```cs
    var config = new ClientConfiguration()
               .LoadFromEmbeddedResource(typeof (Program),
               "Client.xml");

    var system = ActorSystem.Configure()
                .Client()
                .From(config)
                .Register(typeof (ChatServer).Assembly)
                .Done();
```
## Configuring your application as a Cluster
```cs
    var config = new ClientConfiguration()
               .LoadFromEmbeddedResource(typeof (Program),
               "Cluster.xml");

    var system = ActorSystem.Configure()
                .Cluster()
                .From(config)
                .Register(assembly)
                .Done();
```
# Ways to Configure the `ActorSystem`

## From an Embedded Resource
You can load your Orleans configuration from an XML file embedded in an assembly.

Add an XML file to your project and set the **Build Action** to `Embedded Resource` and set **Copy to Output Directory** to `Do not copy`.
```cs
    var config = new ClientConfiguration()
               .LoadFromEmbeddedResource(typeof (Program),
               "Client.xml");
```