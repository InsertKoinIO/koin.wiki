# Migrating to 0.6.x

* No more need of `getKoin()`
* Any `startContext()` or `startAndroiContext()` have been renamed to `startKoin()`
* `KoinComponent` interface can be used to bring Koin power to any class if needed
* to set a property, use the `setProperty()`function
* close your Koin context with `closeKoin()`

# Migrating to 0.5.x

No need anymore of implmenting `KoinContextAware` in your `Application` class. Just use `startAndroidContext` function from your `Application` class.

Koin-Android packages have been moved. You need to clean stuffs and re-import in AndroidModule.
Also any `by inject()` or `by property()` must be reimported.

# Migrating to 0.4.x

If you were using Koin in version 0.3.x or below, 0.4.x brings some breaking changes. This new version makes Koin concepts easier to understand.


One of the main restriction of 0.3.x is the need to describe a scope per module class. 
In 0.3.x, you could have:

```kotlin
class TasksActivityModule : AndroidModule() {
    override fun context() = declareContext {
        scope { TasksActivity::class }
        provide { TasksFragment() }
        provide { TasksPresenter(get()) } bind { TasksContract.Presenter::class }
    }
}

class TaskDetailActivityModule : AndroidModule() {
    override fun context() = declareContext {
        scope { TaskDetailActivity::class }
        provide { TaskDetailFragment() }
        provide { TaskDetailPresenter(getProperty(TaskDetailActivity.EXTRA_TASK_ID), get()) } bind { TaskDetailContract.Presenter::class }
    }
}

class RepositoryModule : AndroidModule() {
    override fun context() = declareContext {
        provide("remoteDataSource") { FakeTasksRemoteDataSource() }
        provide("localDataSource") { TasksLocalDataSource(applicationContext) }
        provide(bind = TasksDataSource::class) { TasksRepository(get("remoteDataSource"), get("localDataSource")) }
    }
}
```

Now you can write all in one module:

```kotlin
class TodoAppModule : AndroidModule() {
    override fun context() = applicationContext {
        context(name = "Tasks") {
            provide { TasksFragment() }
            provide { TasksPresenter(get()) } bind TasksContract.Presenter::class
        }

        context(name = "TaskDetail") {
            provide { TaskDetailFragment() }
            provide { TaskDetailPresenter(getProperty(TaskDetailActivity.EXTRA_TASK_ID), get()) } bind TaskDetailContract.Presenter::class
        }

        provide("remoteDataSource") { FakeTasksRemoteDataSource() }
        provide("localDataSource") { TasksLocalDataSource(applicationContext) }
        provide{ TasksRepository(get("remoteDataSource"), get("localDataSource")) } bind TasksDataSource::class
}
```

## Changes

_DSL_

* `declareContext{}` has been renamed `applicationContext{}`, and behind gives a better idea that you are describing your application context (the root context of your app)
*  `scope(){}`has been dropped for `context(){}` - *context* describes a sub context of your application, has a a name and can have also sub context itself (sub contexts are hierarchicals)
* `bind{}` doesn't need lambda anymore to declare your bound class, but just the class in argument: `bind()`

_Core_

* `KoinContext.release()` is now called with context's name, no owner class instance

## New features

_DSL_

* `provideFactory` is a DSL keyword to provide a factory definition instead of singleton

_Core_

* `KoinContext.dryRun()` help to run your modules and check if every dependency can be injected


## Context & Scope
You can still declare several modules and lazy link them as in previous versions.

Context declaration is now easier. It offers you a way of grouping instances, in order to drop them later according to your life cycle (scope handle).


