    using System;
    using System.Reflection;
    using System.Threading;
    using System.Threading.Tasks;
    using Orleankka;
    using Orleankka.Playground;

    namespace OrTest
    {
        [Serializable]
        public class Oi
        {
            public string Mesasge { get; set; }

            public Oi(string mesasge)
            {
                Mesasge = mesasge;
            }
        }

        [Serializable]
        class MessageOne  
        {
        }

        class MyActor : Actor
        {

            public void Handle(Oi message)
            {
                Console.WriteLine(message.Mesasge);
            }

            public object Handle(MessageOne message)
            {
                return "yo";
            }

        }
        public class Class1
        {
            public static void Main(string[] args)
            {
                var system = ActorSystem.Configure().Playground().Register(Assembly.GetExecutingAssembly()) // register assembly which contains Greeter actor
                    .Done();
            
                Task.Run(async () =>
                {
                    var actor = system.ActorOf<MyActor>("myActor");
                    var x = await actor.Ask<object>(new MessageOne());
                    await actor.Tell(new Oi("matey"));
                    Console.WriteLine(x);
                }).Wait();
         
                Thread.Sleep(10000);

            }
        }
   
    }
