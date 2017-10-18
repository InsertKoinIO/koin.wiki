To describe your module, you can use the following **Koin DSL** keywords:
* `applicationContext` the root context application
* `provide { /* component definition */ }` declares a component for your [Module](https://github.com/Ekito/koin/wiki#module-class) - You provide a function to instantiate your component
* `provideFactory { /* component definition */ }` declares a factory component for your [Module] -
 Instance is created each time - You provide a function to instantiate your component
* `bind (/* compatible class */)` [bind](https://github.com/Ekito/koin/wiki#type-binding) a compatible type for *provided definition* (use it behind provide{} expression)
* `get()` resolve a component dependency
* `context (/* name */)` declare a subcontext for your components

_NB_: In Koin **all your components are singletons**, whereas you need to use provideFactory. Use the **sub contexts** to handle your components life cycle and release them when needed.
