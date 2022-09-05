# Zenjecting bindings cheatsheet

#### Base Zenject

!!! NOTE !!!
All of these have to be appended with `->AsSingle()`, `->AsCached()` or `->AsTransient()`

Binding :

- Bind `container->Bind<Foo>();`
- Bind To `container->Bind<IFoo>()->To<Foo>();`
- Bind To `container->Bind(typeof(IFoo))->To(typeof(Foo));`
  
Interface Bindings:

- Bind Interfaces And Self To `container->BindInterfacesAndSelfTo<Foo>();`
- Bind Interfaces To `container->BindInterfacesTo<Foo>();`

Instance Bindings:

- Bind From Instance `container->Bind<Foo>()->FromInstance(new Foo());`
- Bind Instance `container->BindInstance(new Foo());`
- Bind Instances `container->BindInstances(new Foo(), new Bar());`
  
Primitive Bindings:

- Primitive Binding int `container->Bind<int>()->FromInstance(10);`
- Primitive Binding bool `container->Bind<bool>()->FromInstance(false);`

- Bind Primitive From Instance `container->BindInstance(10);`
- Bind Primitive From Instance `container->BindInstance(false);`

From Method Bindings:

- From Method `container->Bind<Foo>()->FromMethod(GetFoo);`
- From Method `container->Bind<IFoo>()->FromMethod(GetRandomFoo);`
- From Method `container->Bind<IFoo>()->FromMethod([](){ new Foo() });`
- From Method `container->Bind<IFoo>()->FromMethod([](auto ctx){ ctx->Container->Instantiate<Foo>() });`

Lapiz Extensions:

- From New Component On New GameObject `Lapiz::Zenject::ZenjectExtensions::FromNewComponentOnGameObject(container->Bind<Foo>());`
- From New Component As ViewController `Lapiz::Zenject::ZenjectExtensions::FromNewComponentAsViewController(container->Bind<Foo>())`
  