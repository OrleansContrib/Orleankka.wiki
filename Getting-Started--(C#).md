This tutorial is intended to give an introduction to using Orleankka by creating a simple greeter actor using C#.

## Set up your project

Start visual studio and create a new C# Console Application.
Once we have our console application, we need to open up the Package Manager Console and type:

```PM
PM> Install-Package Orleankka
```

Then we need to add the relevant using statements:

```csharp
using System;

using Orleankka;
using Orleankka.CSharp;

namespace ConsoleApplication11
{
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

## Create your first actor

First, we need to create a message type that our actor will respond to:

```csharp
using System;

using Orleankka;
using Orleankka.CSharp;

namespace ConsoleApplication11
{
    // Create an (immutable) message type that your actor will respond to
    // and mark it with [Serializable] attribute
    [Serializable]
    public class Greet
    {
        public Greet(string who)
        {
            Who = who;
        }
        public string Who { get; }
    }

    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

Once we have the message type, we can create our actor:

```csharp
using System;

using Orleankka;
using Orleankka.CSharp;

namespace ConsoleApplication11
{
    public class Greet
    {
        public Greet(string who)
        {
            Who = who;
        }
        public string Who { get; }
    }

    // Create actor class by inheriting from Actor
    public class GreetingActor : Actor
    {
        // Declare hander method for message type defined above
        void On(Greet x) { Console.WriteLine("Hello {0}", greet.Who)); }
    }

    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

Now it's time to consume our actor, we do so by configuring and starting `ActorSystem` and using `ActorOf` method to get proxy reference to our actor.

```csharp
using System;

using Orleankka;
using Orleankka.CSharp;

namespace ConsoleApplication11
{
    [Serializable]
    public class Greet
    {
        public Greet(string who)
        {
            Who = who;
        }
        public string Who { get; }
    }

    public class GreetingActor : Actor
    {
        void On(Greet x) { Console.WriteLine("Hello {0}", greet.Who)); }
    }

    class Program
    {
        static void Main(string[] args)
        {
            // Configure a new actor system (a container for your actors)
            var system = ActorSystem.Configure()
                // Use playground actor system configuration suitable for demos
                .Playground()
                // Use special extension method to register all actors in a given assembly
                .CSharp(x => x.Register(Assembly.GetExecutingAssembly()))
                .Done();   
            
            // Start the actor system
            system.Start();
             
            // Get a proxy reference to an actor.
            // You don't need to pre-create an actor -
            // it will be automatically activated by the system
            var greeter = system.ActorOf<GreetingActor>("greeter");

            // Send a message to the actor and 
            // wait until message is processed
            greeter.Tell(new Greet("World")).Wait()
            
            Console.ReadLine();
        }
    }
}
```

That is it, your actor is now ready to consume messages.