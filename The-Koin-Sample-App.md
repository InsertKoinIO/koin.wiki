# The weather sample app

The Koin project own an Android app, which tries to cover general dependency injection usecases with Koin. You can find the app sources here: [koin-sample-app](https://github.com/Ekito/koin/tree/master/koin-android/koin-sample-app)

## About the app

The weather app demo is a small app, which main view offers weather for given entered location. Just hit the FAB button, give an address and the weather will show up.

## Starting Koin

Once you have declared your Koin dependency in your gradle file (check latest version [here](https://github.com/Ekito/koin)), you're ready to go!

### Android Application

The first thing to do is to make your app being **KoinContextAware**. The [MainApplication](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/MainApplication.kt) class extends the `KoinContextAware`interface and implement a backing property for `KoinContext`

```Kotlin
class MainApplication : Application(), KoinContextAware {

   // Koin Context
    override val koinContext = newKoinContext(this, allModules())

    override fun onCreate() {
        super.onCreate()
        //Koin is ready to use!
    }
}
```

Your Koin context is initialized thanks to the `newKoinContext()` function builder with the following:
```Kotlin
newKoinContext(this, allModules())
```

You are now ready to 

_NB_: `allModules()` is a function that return a list of `AndroidModule`
 
 
## Modules

You have to declare your dependencies with the Koin DSL. 


### Koin DSL

To describe your module, you can use the following **Koin DSL** keywords:

* `provide { /* component definition */ }` declares a component for your [Module](https://github.com/Ekito/koin/wiki#module-class) - You provide a function to instanciate your component
* `bind {/* compatible type */}` [bind](https://github.com/Ekito/koin/wiki#type-binding) a compatible type for *provided definition* (use it behind provide{} expression)
* `get()` resolve a component dependency
* `scope {/* scope class */}` use the given [scope](https://github.com/Ekito/koin/wiki#scopes) for current module's definitions

### Weather App Modules

Modules have been gathered in a [dedicated file](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt). This file describes the following modules:

* [WeatherModule](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt#L24) - Weather view module 
* [MainModule](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt#L24) - Global definitions
* [WebModule](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt#L43) - Web services components

MainModule & WebModule are declaring singletons components (RxScheduler, OkHttp client, Retrofit Web Services).

WeatherModule declares a WeatherView presenter, that is scoped with the WeatherView activity.

### Components resolution

```kotlin
class WeatherModule : AndroidModule() {
    override fun context() =
            declareContext {
                //...
                provide { WeatherPresenter(get(), get()) }
            }
}
```

You can directly bind any components in constructor, with `get()` operator in your module. This will solve the right instance on resolution time. Here, we resolve needed depencies for `WeatherPresenter` class.
 

### Scopes & Interface Bindings

WeatherModule is [scoped to WeatherActivity](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt#L29). 

```kotlin
scope { WeatherActivity::class }
```

When the activity will `release` its scope, this will drop all instances from this scope.  If no scope is specified, the *root scope* is then used to store your components. 


The `WeatherPresenter` component is also bound to `WeatherContract.Presenter` interface, thanks to explicit binding:

```kotlin
provide { WeatherPresenter(get(), get()) } bind { WeatherContract.Presenter::class }
```
 
## The Weather View

The [weather view](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/weather/WeatherActivity.kt) consists of an Activity, displaying weather content. It implements `WeatherContract.View` interface.

Once FAB has been clicked, `displayWeather()` will be called.

### Injection

Injection of presenter is done with `by ìnject()` function like follow:

```kotlin
class WeatherActivity() : AppCompatActivity(), WeatherContract.View {

    override val presenter: WeatherContract.Presenter by inject()
    
}
```

Note that the `by ìnject()` function is only used for Android classes. Else injection is done by constructor directly, thanks to constructor injection.


### Properties

In Koin, you can also set/inject properties. You can do it directly on context like follow:

```kotlin
// Fill external url property with Android string
koinContext.setProperty(WebModule.SERVER_URL, resources.getString(R.string.server_url))       
```
and inject it in any module definition:

```kotlin
// retrieve SERVER_URL string
provide { retrofitWS(get(), getProperty(SERVER_URL)) }
```

You can also use the `by property()` in Android classes.

### Releasing scope

A scope is a set of instances. The idea is to handle different components lifecycle and then release components with your needs.

In weather view Activity, we release the _WeatherActivity_ scope on `onDestroy()`:

```kotlin
override fun onDestroy() {
        super.onDestroy()
        release(this)
    }
```

This will drop all instances for _WeatherActivity_ scope (our WeatherPresenter component here).

## Testing

You can also reuse modules for testing purpose. Here below, we build presenter and web modules, while inject TestSchedulerProvider to help test RxJava services. You can check the [weather presenter test](https://github.com/Ekito/koin/blob/master/koin-android/koin-sample-app/src/test/java/fr/ekito/myweatherapp/weather/WeatherPresenterTest.kt) file.

You need to build your context manually: `Koin().build(/* module list */)`

```kotlin
    lateinit var presenter: WeatherContract.Presenter
    @Mock lateinit var view: WeatherContract.View
    @Mock lateinit var weatherWS: WeatherWS

    @Before
    fun before() {
        MockitoAnnotations.initMocks(this)
        val context = Koin().build(arrayListOf(TestWebServicesModule(), WebModule(), WeatherModule()))

        // inject server property
        context.setProperty(WebModule.SERVER_URL, TestWebServicesModule.SERVER_URL)

        presenter = context.get()
        presenter.view = view
    }
```

The `context` KoinContext property, will help you inject any component with `context.get()` 