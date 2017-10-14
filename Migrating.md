# Migrating your code to 0.4.x

If you were using Koin in version 0.3.x or below, 0.4.x brings some breaking changes. This new version tries to brings things easier to understand. One of the main problem of 0.3.x is the constraint to describe a scope per module. 
 
Here is an overview of the new features of 0.4.0 release:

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

## 0.4.0 Changes

* `declareContext` has been renamed `applicationContext`, and behind give a better idea that you are describing your application context
*  `scope()`has been dropped for `context()` - *context* describes a sub context of your application, has a a name and can have also sub context itself (sub contexts are hierarchicals)
* `bind` doesn't need any more to declare your bound class, but just the class in argument
* `KoinContext.release()` is called with context's name, not class/owner instance anymore  

## New features
* `KoinContext.dryRun` help to run your modules and check if every dependency can be injected
* `provideFactory` is a DSL keyword to provide a factory definition instead of singleton

## Context & Scope
You can still declare several modules and lazy link them as usual.

Context declaration is now easier. It offers you a way of grouping instances, in order to drop them later according to your lifecycle.


