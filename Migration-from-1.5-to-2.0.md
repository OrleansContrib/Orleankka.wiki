## Transitional version

It might be hard to migrate huge codebase from Orleankka 1.5 to Orleankka 2.0 in a one shot, so we prepared an alternative migration procedure you can follow to change/fix the code incrementally.

There is a special **2.0.0-transitional-XXX** version of Orleankka's packages which you can use to smooth the migration. The idea behind transitional packages is to keep the change surface area small and not feel overwhelmed with _so many changes at  once_. 

Start from `2.0.0-transitional-004` and then update iteratively. Each new transitional version will be removing a single feature (that will be documented), keeping all changes in one iteration similar and small. At least this is the plan. The full list of removed features (from 1.5 to 2.0) can be found [here](https://github.com/OrleansContrib/Orleankka/releases/tag/2.0.0).

## 2.0.0-transitional-002

There no api changes here except minor configuration differences. This is basically Orleankka 1.5 compiled against Orleans 2.0.3. 

- New `Builder(Action<ISiloHostBuilder>)` and `Builder(Action<IClientBuilder>)` methods on `ClusterActorSystem` and `ClientActorSystem` respectively. All of the latest configuration extensions in Orleans are done against those interfaces. For example OrleansDashboard registration is done via `ISiloHostBuilder` extension method.
- `force` argument was removed from `ClusterActorSystem.Stop()` 
- If you were using `ClusterConfiguration.AddMemoryStorageProvider("MemoryStore")` extension, in Orleans 2.0 it is an extension to `ISiloHostBuilder`. In this version `UseInMemoryGrainStore` extension was added to `ClusterActorSystem` to replicate this functionality
- If you were using Azure's blob storage provider you can find `AddAzureBlobGrainStorage` as extension to `IServiceCollection`. Same for `UseAzureTableReminderService`
- In Orleans 2.0 logging is done via `Microsoft.Extensions.Logging` so reference `Microsoft.Extensions.Logging.Console` package and use `AddLogging` extension method to `IServicesCollection`
- This version was checked and is confirmed to be working with OrleansDashboard 2.0.5 (this includes patch from @jkonecki)
- `StreamProvider<T>` extension method was removed from both cluster and client system. 

If you use declarative stream subcriptions feature you need to:
- For TCP streaming (SMS), use `UseSimpleMessageStreamProvider("sms", o => o.Configure(x => x.FireAndForgetDelivery = false));` method
- For azure queue streams or any other persistent streams (event hub, etc) - use native registration methods on `ISiloHostBuilder` and `IClientBuilder` respectively. Then register names of the providers in cluster actor system by using `RegisterPersistentStreamProviders("name1", "name2")` method. See example for azure queue stream provider [here](https://github.com/OrleansContrib/Orleankka/blob/8a92d2d37c166e1b25ab2b929694fc719329888f/Source/Orleankka.Tests/Testing/TestActions.cs#L48)  

## 2.0.0-transitional-003

Dashboard integration was fixed and fully tested against 2.0.5

## 2.0.0-transitional-004

Fixed weird issue with orleans codegen not being able to find auto-generated interface assembly

## 2.0.0-transitional-007

Added support for using multiple clients with different set of actor interfaces in the same process

## 2.0.0-transitional-008

Minor bugfix release