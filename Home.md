# Koin Framework

### Module class

Write a class that extends the [AndroidModule]() class (an Android specialized Koin [Module]()). Open a declaration section wihtin the `declareContext` function, for the `context()` method. The `declareContext` function brings you the Koin context and its DSL to work with your dependencies. All the features below can be used here, or on a built context from **Koin builder**.

The `AndroidModule` brings Androdi resouces within modules:

* `applicationContext` - registered Android application context
* `resources` - Android resources
* `assets` - Android assets

YHere is a complete [example]() below:

```Kotlin
class MyModule : AndroidModule() {
	override fun context() =
	    declareContext {
		// Scope MainActivity
		scope { MainActivity::class }

		// provided WeatherService
		provide { WeatherService(get()) }
		// create OkHttpClient
		provide { createClient() }
		// Create retrofit services with Android URL String
		provide { retrofitWS(get(), resources.getString(R.string.server_url)) }
	    }

    private fun createClient(): OkHttpClient {}
    private fun retrofitWS(okHttpClient: OkHttpClient, url: String): WeatherWS {}
    
}
```

### Providing a bean definition 

Whitin `declareContext` function or on a Koin context object, you can use the `provide` function for functional declaration (lambda containing your component instantiation). This will provide a **singleton** instance for your component.

```kotlin
declareContext {
    // provide Singleton definition for ServiceB
    provide { ServiceB()}
}
```

### Resolve a dependency

In a Koin module, you can resolve an component instance with the `get()` function:

```kotlin
// used classes
class ServiceB() {//...}
class ServiceA(val serviceB: ServiceB) {//...}

//in a module context
declareContext {
    // Resolving needed dependency with get()
    provide { ServiceA(get())}
}
```

Instance resolution will be made lazily: instance will be created/resolve when you will ask for it.


### Type Binding

Once you have declare a component, you can specify additional type that can be used to instantiate it with `bind {}`. For example:

```kotlin
// interface
interface Processor {
    fun processing()
}
// component with interface
class ServiceB() : Processor {//...}

//in a module context
class MyModule : AndroidModule() {
	 override fun context() = declareContext {
	    // definie ServiceB and allow binding with Processor
	    provide { ServiceB()} bind { Processor::class }
	}
}
```
This way, we provide a component that can be bound to ServiceB::class &  DoSomething::class.

```kotlin
val context = Koin().build(MyModule())
val processor = context.get<Processor>()
processor.processing()
```

### Android Application Context

Koin-Android provides a way to inject Android `ApplicationContext` for loading your modules. This way you will gain access to it, in your module context:

```Kotlin
// fill applicationContext for Koin context
val ctx = Koin().init(applicationContext).build(modules...)
```

This also allows to bring resouces and assets in your [AndroidModule]() class.

```Kotlin
// use an Android String for URL
provide { retrofitWS(get(), resources.getString(R.string.server_url)) }
```


### Starting Koin Context

To setup your App, you need to use [KoinContextAware]() interface on your Application class:

```Kotlin
class MainApplication : Application(), KoinContextAware {

    /**
     * Koin context
     */
    lateinit var context: KoinContext

    /**
     * KoinContextAware getter
     */
    override fun getKoin(): KoinContext = context

    override fun onCreate() {
        super.onCreate()

        // init Koin with NetworkModule module
        context = Koin().init(this).build(MyModule())
    }
}
```


### Koin everywhere

When you have setup your project with `KoinContextAware`, you can use the **Android Koin extensions** to retrieve your **KoinContext** from anywhere. Extensions are available on:

* Application
* Activity
* Fragment

Just use the `getKoin()` function to get your Koin context.


### Easy dependency injection

When Koin has been configured for your application, you can use the `by inject<>()` function to inject your Activity or Fragment with your desired component:

```Kotlin
class MainActivity : AppCompatActivity() {

    // inject my WeatherService 
    val weatherService by inject<WeatherService>()
    
    override fun onCreate(savedInstanceState: Bundle?) {
    	super.onCreate(savedInstanceState)
       setContentView(R.layout.activity_main)
       
       // can use injections from here
       weatherService.getWeather()
    }
}
```

You can also get manually any component from the Koin context, with the `getKoin().get<>()` function:

```Kotlin
val weatherService = getKoin().get<WeatherService>()
```


### Loading mulitple modules

You can load several modules, into in your context like below:

```kotlin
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

// load them all
val context = Koin().build(ModuleB(), ModuleA())
```

Resulting context will contain components from ModuleB and ModuleA.


### Scopes

**A scope is an isolated space**, where you gather components instances. **By default, all components are setup at root scope**. Each component will be resolved against its scope. Let's take an example:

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

// run context
val context = Koin().build(MainActivityModule(), NetworkModule())
```

The context will contains 2 scopes:

* Root scope : NetworkModule instances
* MainActivity scope : MainActivityModule instances

When you retrieve `OkHttpClient ` component, you will resolve it from **root scope**. Each time you retrieve `WeatherService `, you will resolve it from **MainActivity scope**.

The scope idea is to allow handle/differentiate module lifecycles & instances. You can release an entire scope, example for an Activity module:

```Kotlin
// release all instances from ServiceA scope
context.release(MainActivity::class)
```

### Safely resolving a dependency

If you are not sure about a dependency, you can resolve it safely with `getOrNull()`:

```kotlin
val ctx = Koin().build(MyModule())

// will throw NoBeanDefFoundException if not found
val serviceA = ctx.get<ServiceA>()

// will return null if not found
val serviceA = ctx.getOrNull<ServiceA>() 
```

### Runtime Safety, Compiled code base & Lazy linking

All your definitions are checked at compile time (your code is compiling), and the linking with `get()` is resolved lazily. Then your module definitions are entirely refactored with your code base, and the execution is safely linked.

If needed, you can use any safe operator like `getOrNull()`or `injectOrNull()` to protect your code. No need of extra compilation or code generation while defining your modules, the `get()` function ask the container for given definition. But all of these definitions are resolved lazily (at runtime), when you ask the dependency. That means that your can provide later definition:

```kotlin
// used classes
class ServiceB() {//...}
class ServiceA(val serviceB: ServiceB) {//...}

class MyModule : Module() {
    override fun context() {
        declareContext {
            // will resolve for ServiceB
            provide { ServiceA(get()) }
        }
    }
}
```

From here you can:

1. load another module with it, at start. Check [Loading mulitple modules](#loading-mulitple-modules) section
2. provide later, a definition on context


In case 2, provide a late definition:

```kotlin
val ctx = Koin().build(SampleModule())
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