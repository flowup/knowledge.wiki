# Services and injections

[origonal source Angular 2 Services Singleton confusion](https://groups.google.com/forum/#!topic/angular/Sh-iKbW4RWs)

### tl;dr
Singleton is by default. Every child has same singleton as the parent. It means that if if you want factory you need to add provider for every component (child) that wants its own factory.

## Longer explanation

Everything is a singleton already. Let's see it with a few examples:

```ts
class Service {}

@Component({})
class MyComponent {
 constructor(svc: Service) {}
}

bootstrap(MyComponent, [Service]);
```

At this point Service is the same instance for the entire application. So if you have N components listen to this service, and one of them modifies something in it, all of them will be aware of that change.

Now, what if I want Service to be visible in just one component? So you use "providers"

```ts
class Service {}

@Component({})
class ChildCmp {
 constructor(svc: Service) {} // Same instance as in the parent
}

@Component({ providers : [Service], directives : [ChildCmp]] })
class MyComponent {
 constructor(svc: Service) {}
}

@Component({})
class AnotherComponent {
 constructor(svc: Service) {} // <<< FAIL! Has no provider for Service!
}

bootstrap(MyComponent); // Removed [Service], now it lives in the component
```

With this Service is visible only to the component itself and its children and all of them will share the same instance. 

Well, again, what if I want my main component have one instance and its children have another one? Very simple, you just override the instance by specifying providers in the children component.

```ts
class Service {}

@Component({ providers : [Service] }) // Override parent's Service instance
class ChildCmp {
 constructor(svc: Service) {} // This instance is not the same as the parent
}

@Component({ providers : [Service], directives : [ChildCmp] })
class MyComponent {
 constructor(svc: Service) {}
}
```


In short : Just specify the Service once for the parent component and the component itself and all of its children will share the same instance and everytime you want a new instance just override it by passing it through providers :D