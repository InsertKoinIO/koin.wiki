# A complete tutorial

*still under writing*


```Kotlin
val myContext = Koin().init(applicationInstance).build(MyModule())
```

This will return a [KoinContext](https://github.com/Ekito/koin/wiki#android-application-context) object. Koin proposes the [KoinContextAware](https://github.com/Ekito/koin/wiki#starting-koin-context) interface, to help define and bring your Koin context all over your app. Configure it

## Sample App

You can find a demo app here: [github sources](https://github.com/Ekito/koin/tree/master/koin-android/demo-app)

This sample shows the basic concepts of:

* A [Module](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/koin/MyModule.kt) -- Module example to create okhttpClient, retrofit and web service component
* An [Application](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/MainApplication.kt) -- Setup for loading module with Android application
* An [Activity](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/MainActivity.kt) -- Inject `WeatherService` into MainActivity

The snippet below declares compoents [scoped](https://github.com/Ekito/koin/wiki#scopes) for MainActivity class:

```Kotlin
class MyModule : AndroidModule() {

    val TAG = MyModule::class.java.simpleName

    override fun context() =
            declareContext {
                // Scope for MainActivity
                scope { MainActivity::class }
        
                // provided some components
                provide { WeatherService(get()) }
                provide { createClient() }
        
        // build retrofit web service with android String resource url
                provide { retrofitWS(get(), resources.getString(R.string.server_url)) }
            }

    private fun createClient(): OkHttpClient {//return OkHttpClient}

    private fun retrofitWS(okHttpClient: OkHttpClient, url: String): WeatherWS { // create retrofit WeatherWS class}
}
```

**AndroidModule** also gives you the possibility to retrieve Android resources directly in your module context (*ApplicationContext*, *Resources* & *Assets*). e.g: You can retrieve an Android string resouce like this:

```Kotlin
resources.getString(R.string.server_url)
```