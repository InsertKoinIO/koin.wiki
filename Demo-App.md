# A complete tour ok Koin - The weather demo app

The Koin project own an Android demo app, which tries to cover globally the usecases with Koin. 

<screenshots>


## Starting with Koin

First thing to check is your dependency:

```gradle
compile 'org.koin:koin-android:$last_version'
```
$last_version represents the last version of Koin, that you can found on

_Application_

```Kotlin
val myContext = Koin().init(applicationInstance).build(MyModule())
```

This will return a [KoinContext](https://github.com/Ekito/koin/wiki#android-application-context) object. Koin proposes the [KoinContextAware](https://github.com/Ekito/koin/wiki#starting-koin-context) interface, to help define and bring your Koin context all over your app. Configure it

## First modules

## The Weather View

### Injection

### Scopes

## Dealing with RxJava

## Testing

