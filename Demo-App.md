# A complete tour ok Koin - The weather demo app (still in progress)

The Koin project own an Android demo app, which tries to cover globally the usecases with Koin. 

<screenshots>


## Starting with Koin

### Gradle dependency
First thing to check is your dependency:

```gradle
compile 'org.koin:koin-android:$last_version'
```
$last_version represents the last version of Koin, that you can found on

### Android Application

[MainApplication](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/MainApplication.kt)

```Kotlin
class MainApplication : Application(), KoinContextAware {

    /**
     * KoinContext property
     */
    lateinit var koinContext: KoinContext

    /**
     * KoinContext getter
     */
    override fun getKoin(): KoinContext = koinContext

    override fun onCreate() {
        super.onCreate()

        // init Koin with NetworkModule module
        koinContext = Koin().init(this).build(allModules())
        // Fill url property
        koinContext.setProperty(WebModule.SERVER_URL, resources.getString(R.string.server_url))

        Iconify.with(WeathericonsModule())
    }
}
```

[**KoinContextAware**](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/MainApplication.kt#L13)

[Init module](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/MainApplication.kt#L29)

```Kotlin
koinContext = Koin().init(this).build(allModules())
```

## Modules

[All modules](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt)

* [WeatherModule](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt#L24) - Weather view module 
* [MainModule](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt#L24) - Global definitions
* [WebModule](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt#L43) - Web services components

MainModule & WebModule declare singlestons.

WeatherModule is [scoped to WeatherActivity](https://github.com/Ekito/koin/blob/master/koin-android/demo-app/src/main/kotlin/koin/sampleapp/di/all_modules.kt#L29).

## The Weather View



### Injection

### Scopes

## Dealing with RxJava

## Testing

