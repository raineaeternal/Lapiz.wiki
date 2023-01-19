Zenject is a lightweight dependency injection framework build for Unity3D. It can be used to turn your project into a collection of loosely coupled parts with highly segmented responsibilities which Zenject will then glue together in many different ways. This allows you to easily write, re-use and refactor your code in a scalable and flexible way.

Much of Beat Saber is built on top of Zenject. Using it in your mod can allow you to easily interface with the game's features, functions and UI.

# What is Dependency Injection?
When writing an individual class to achieve some form of functionality, it will likely need to interact with other classes in the system to achieve its goals. One way to do this is to have the class create its dependencies by calling constructors:
```cs
public class Foo
{
    Bar _bar;

    public Foo()
    {
        _bar = new Bar();
    }

    public void DoSomething()
    {
        _bar.YourMom();
        ...
    {
}
```
This is generally fine, but as your project grows it can get unwieldy. All `Foo` should care about is fulfilling its own specific responsibilities. As long as `_bar` has a value, `Foo` is happy. Our class becomes:
```cs
public class Foo
{
    Bar _bar;

    public Foo(Bar bar)
    {
        _bar = bar;
    }

    public void DoSomething()
    {
        _bar.YourMom();
        ...
    {
}
```
This is better, but now whatever class is creating `Foo`, now has the problem of filling in `Foo`'s extra dependencies. And the class that creates `Foo` doesn't really care about what specific implementation of `Bar` that `Foo` uses. So we push the dependency up again. Taking this to an extreme, we will arrive at the application's entry point, at which all dependencies must be satisfied before things start. DI frameworks can help automate the process of handing out all these concrete dependencies, so that we don't need to explicitly do so yourself, like in the above code.