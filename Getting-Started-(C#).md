    using System;
    using System.Reflection;
    using System.Threading;
    using System.Threading.Tasks;
    using Orleankka;
    using Orleankka.Playground;

    namespace OrTest
    {
        [Serializable]
        public class SomeCommand
        {
            public string SomeArgument { get; set; }

            public SomeCommand(string someArgument)
            {
                SomeArgument = someArgument;
            }
        }

        [Serializable]
        class SomeQuery  
        {
        }

        class MyActor : Actor
        {

            //Define handle methods for each message type
            public void Handle(SomeCommand message)
            {
                //Do some work
                Console.WriteLine(message.SomeArgument);
            }

            //Return serializable values for queries 
            public object Handle(SomeQuery message)
            {
                return "someResult";
            }

        }
        public class Program
        {
            public static void Main(string[] args)
            {
 
                
                var system = ActorSystem.Configure().Playground() //use Playground for dev, rather than cluster
                    .Register(Assembly.GetExecutingAssembly()) // register assembly which contains Greeter actor
                    .Done();
            
                Task.Run(async () =>
                {
                    var actor = system.ActorOf<MyActor>("myActor");
                    var x = await actor.Ask<object>(new SomeQuery());
                    await actor.Tell(new SomeCommand("matey"));
                    Console.WriteLine(x);
                }).Wait();
         
                Thread.Sleep(10000);

            }
        }
   
    }
