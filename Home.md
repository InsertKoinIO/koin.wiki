# Koin Framework

This page gather definitions and concepts about the Koin framewwork. To start using Koin, you can follow a complete somple application tutorial on [koin-sample-app](https://github.com/Ekito/koin/wiki/The-Koin-Sample-App) wiki page.

## Koin DSL 

Koin DSL is a Kotlin internal DSL (compatible with you Kotlin application source code), to help you define dependencies and injections in your application.

You need to gather definitions in a module.

### Module

A module is a class that extends [AndroidModule]() or [Module]() classes (the first one is an Android specialized module - can access to Android application context and resources). 

In a module, you a to declare a section with the `declareContext` function, via the `context()` method. The `declareContext` function brings you the Koin context and its DSL to work with your dependencies.

Here is a complete example below:

```Kotlin
class MyModule : AndroidModule() {
    override fun context() =
            declareContext {
                provide { ServiceA(get()) }
                provide { ServiceB() }
                provide { ServiceC(get(), get()) }
            }
}

//for classes
class ServiceA(val serviceB: ServiceB) 
class ServiceB()
class ServiceC(val serviceA: ServiceA, val serviceB: ServiceB)
```

### Android Module

The `AndroidModule` unlock Android resources access for your modules:

* `applicationContext` - Android application context
* `resources` - Android resources
* `assets` - Android assets


### Providing a bean definition

Whitin `declareContext` function, you can use the `provide` function to provide a definition function of your component (a lambda expression that creates your component). This will provide a  bean definition, and later resolved as a **singleton** instance:

```kotlin
declareContext {
    // provide Singleton definition for ServiceB
    provide { ServiceB()}
}

// For class
class ServiceB()
```

_NB_: All components in Koin are singletons. You have to use **scopes** to handle lifecycle for your instances, and drop instances when needed.

### Resolve a dependency

In a Koin module, you can resolve a component instance with the `get()` function:

```kotlin

//in a module context
declareContext {
    // Resolving needed dependency with get()
    provide { ServiceA(get())}
}

// for classes
class ServiceB()
class ServiceA(val serviceB: ServiceB)
```

Instance resolution is lazy by nature. Instance will be created/resolved when you will ask for it.


### Type Binding

**Koin doesn't do any reflect nor proxy generation**. When your provide a bean, this bean can only be resolved to with its concrete type (no subtype).

You can specify an additional **compatible type** that can be used to instantiate it with `bind {}`. Then you can for example, specify an interface to bind a component:

```kotlin
class MyModule : AndroidModule() {
	 override fun context() = declareContext {
	    // define ServiceB and allow binding with Processor interface
	    provide { ServiceB()} bind { Processor::class }
	    
	    // Processor can be resolved with ServiceD
	    provide { ServiceD(get()) }
	}
}

//for classes
interface Processor {
    fun processing()
}
class ServiceB() : Processor {}
class ServiceD(val processor : Processor)
```


## Koin for Android

### Setup

To setup your Android app, just extends KoinContextAware and override koinContext property with a KoiContext builder function (`newKoinContext`or `lazyKoinContext`):

```Kotlin
class MainApplication : Application(), KoinContextAware {

     // Your Koin Context here
    override val koinContext = newKoinContext(this, allModules())

}
```

In your AndroidModule classes, you have access to applicationContext, resources and assets in your [AndroidModule]() class. You can use it like below:

```Kotlin
// use an Android String for URL
provide { retrofitWS(get(), resources.getString(R.string.server_url)) }
```

### Koin everywhere

When you have setup your project with `KoinContextAware`, you can use the **Android Koin extensions** to retrieve your **KoinContext** from anywhere. Extensions are available in:

* Application
* Activity
* Fragment
* Context
* Service

If you need to manually accesss to KoinContext, just use the `getKoin()` function to get your Koin context.


### Inject your dependencies

Once Koin has been configured for your application, you can use the `by inject<>()` function to inject your Activity, Fragment or Service with your desired component. Below, injection of WeatherService component:  

```Kotlin
class MainActivity : AppCompatActivity() {

    // inject my WeatherService 
    val weatherService by inject<WeatherService>()
    
    override fun onCreate(savedInstanceState: Bundle?) {
    	super.onCreate(savedInstanceState)
       
       // can use injections from here
       weatherService.getWeather()
    }
}
```

## Advanced features

### Loading multiple modules

KoiContext builder functions (`newKoinContext`or `lazyKoinContext`) allow to load several modules, into in your context like below:

```kotlin
// load modules
newKoinContext(this, listof(ModuleB(), ModuleB()))

class ModuleB : AndroidModule() {
    override fun context() =
        declareContext {
            provide { ServiceB() }
        }
    }
}

class ModuleA : AndroidModule() {
    override fun context() =
        declareContext {
			  // Resolve ServiceB
            provide { ServiceA(get()) }
        }
    }
}
```

You can also use a function to return your definition list:

```kotlin
// function gathering all module definitions
fun all_modules() = listof(ModuleA(), ModuleB())
```

### Scopes

**A scope is an isolated space**, to gather your components instances. **By default, all components are setup at root scope**. Let's take an example:

```kotlin
class MainActivityModule : Module() {
    override fun context() =
            declareContext {
                // Scope MainActivity
                scope { MainActivity::class }
                
                // provided WeatherService
                provide { WeatherService(get()) }
            }
}

class NetworkModule : Module() {
    override fun context() =
            declareContext {                
					// create OkHttpClient
                provide { createClient() }
                // Create retrofit services with Android URL String
                provide { retrofitWS(get(), resources.getString(R.string.server_url)) }
            }
}
```

The Koin context will contains 2 scopes:

* Root scope : NetworkModule instances
* MainActivity scope : MainActivityModule instances

When you retrieve `OkHttpClient ` component, you will resolve it from **root scope**. Each time you retrieve `WeatherService `, you will resolve it from **MainActivity scope**.

The scope idea is to allow handle/differentiate module instances lifecycles. You can release an entire scope, example for an Activity module:

```Kotlin
// release all instances from ServiceA scope
context.release(this) // this = MainActivity instance
```

### Runtime Safety, Compiled code base & Lazy resolution

All your definitions are checked at compile time (your code is compiling), and the linking with `get()` is resolved lazily. Then your module definitions are entirely refactored with your code base, and the execution is safely linked.

_But_: there is no check of yoru graph dependency. If you have missed to provide a bean definition, Koin will throw an error when it will try to resolve it

No need of extra compilation or code generation while defining your modules, the `get()` function ask the container for given definition. But all of these definitions are resolved lazily (at runtime), when you ask the dependency. That means that your can provide later definition:

```kotlin
class MyModule : Module() {
    override fun context() {
        declareContext {
            // will resolve for ServiceB
            provide { ServiceA(get()) }
        }
    }
}

// for classes
class ServiceB() 
class ServiceA(val serviceB: ServiceB)
```

From here you can:

1. load another module with it, at start. Check [Loading mulitple modules](#loading-mulitple-modules) section
2. provide a late definition on context


In case 2, to provide a late definition:

```kotlin
val ctx : KoinContext ...

// Provide a definition for ServiceB
ctx.provide { ServiceB() }
```

### Using properties

You can **inject properties into your context**, directly at start with a map of values via `properties()` function:

```kotlin
val ctx = Koin()
        .properties(mapOf("myVal" to "VALUE!"))
        .build(SampleModule())
```

And retrieve your value from context, with `getProperty()`:

```kotlin
val myVal = ctx.getProperty<String>("myVal")
```

In module definition, this will be done lazily:

```kotlin
class ServiceD(val myVal :String){//...}

class SampleModule : Module() {
    override fun context() =
        declareContext {
            provide { ServiceD(getProperty<String>("myVal"))}
        }
    }
}
```

You can **resolve safely a property** with `getPropertyOrNull()`, which lets you retrieve a nullable property.

To set a property on a context, use the `setProperty(key,value)` function.


### Manually building Koin context