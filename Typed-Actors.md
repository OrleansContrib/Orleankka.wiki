Orleankka offers a few different ways to design your actors. The framework wires-up everything for you.

#Dynamic Actors
With dynamic actors, you define a message class for each message you want to pass.

#Typed Actors
With typed actors there is no need to define message classes. Your inputs to the actor methods are defined as method parameters. You write significantly less code.

|	|Typed Actor	|	Dynamic Actor
|---	|---	|---	
|Inputs	|Parameter Methods	|Individual Classes 
|Methods	|Can be named whatever you like	|Named ``Handle`` or ``On``	
|Invocation	|via ``Call``	|via ``Tell`` and ``Ask``

