Welcome to the MVPMemoryLeak wiki!

# Purpose 
The purpose of this repository is to demonstrate different types of leaks common to Android MVP architecture in Android code. It will also attempt to find solutions to the causes outlined here. This repository also contains details on how to test for leaks without having to watch the profiler, or stumble upon them manually. 

# MVP Architecture 
Model View Presenter is a design paradigm that encourages separation of business logic from view (or some might say even more specifically: Android and Java code).  There are many considerations to take into account but none is more important in Android development than the [Android Activity Lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle). This project centers around [Fragments](https://developer.android.com/guide/components/fragments#Creating) as they are a bit more complex.

## Model 
Contains information to be displayed by the view.
- POJO/PODO, contains no logic.

## View - Activity/Fragment
Provides [Context](https://developer.android.com/reference/android/content/Context) which allows us to interact with the presentation layer.
- In the Android implementation of MVP the `View` is an interface .
- It is implemented by the `Activity` or `Fragment`.
- Attached to the `Presenter` so that it can execute changes to the view state.

## Presenter 
Aware of how to do perform work (via Interactor) and display results (via callback to View).
- Presenter is passed a ViewInterface that is implemented in the Fragment.
- Presenter has view declared as either `val` or `var`.
- As such, `Presenter.destory()` either nulls the view or does not. 

## Interactor 
Encapsulates the logic that performs some work.
- Does work and notifies the caller via specified interface
- Generally unaware of the concurrency details around notifying the caller. 
- `Interactor.destroy()` should apply only to its domain but not guaranteed to work "as expected" either.
- The interactor may also interact with libraries which have unknown behavior. Therefore, the responsibility of not leaking the view is out of scope for this type of object, i.e. it is not concerned with de-referencing the view.

# What is a memory leak?
Basically, a memory leak is caused by an object node that is tied up by a worker thread while also having a strong reference to some other object node, or its references, and so on...  Those objects with strong referents are not marked for collection until they are finished executing, or their referents are no longer running on the active heap. When Garbage collection is executed by the JVM those memory addresses which are marked for collection are reallocated, and those which are not remain allocated as they were originally.

This is problematic for Android Views because there is no (automatic/easy) way to tell whether or not `FragmentB` should be the `FragmentB` from 2 minutes ago or `FragmentB` from 20 seconds ago, or if it should create a new `FragmentB`.  Its default is generally to create a new `FragmentB`, so if `FragmentB` spawns work that runs forever, and that work somehow has a reference to `FragmentB`, then that instance of `FragmentB` will never be deallocated **_if_** we don't deallocate it manually; this is where memory leaks thrive.

With respect to this project, the lifecycle is important because there may be times when a process outlives the view that created it. If good architectural practices are not followed when coding these types of use-cases, we may encounter a memory leak.

## Memory Leak Components
Below are some components of MVP that might present the opportunity to leak memory.

### Presenter
Has many opportunities to cause a leak.  Should be the first line of defense since it usually contains a reference to the view. 

Notice the difference between these [two implementations of a Presenter](https://github.com/tricknology/MVPMemoryLeak/blob/master/app/src/main/java/com/drawingboardapps/memoryleak/mvp/base/ui/mvp/Presenter.kt):
- `NullableViewPresenter` has a nullable reference to `view`: 
  - Which is nulled when the presenter's `destroy` function is [called](https://github.com/tricknology/MVPMemoryLeak/blob/master/app/src/main/java/com/drawingboardapps/memoryleak/mvp/ui/mvp/presenter/NullableViewPresenterBase.kt)
- `FinalViewPresenter` has a final reference to `view`:
  - Cannot be nulled when the presenter's `destroy` function is [called](https://github.com/tricknology/MVPMemoryLeak/blob/master/app/src/main/java/com/drawingboardapps/memoryleak/mvp/ui/mvp/presenter/FinalViewInPresenterBase.kt). 
  - Instead it must be dereferenced another way, generally by dereferencing some proxy(container/delegate/wrapper/etc)'s reference to the view and the presenter's reference to the proxy itself.
    - Like [CompositeDisposable](https://github.com/ReactiveX/RxAndroid/blob/b6dc96c80cd56d2a6b6dc6163d8f05a0c39ed557/sample-app/src/main/java/io/reactivex/rxjava3/android/samples/MainActivity.java), but care must still be taken!  
    - We shouldn't ever rely on **just** _this_ component to do what we expect (as we can see in the project)!

### Interactor 
Can cause a leak in a few different ways but ultimately the mechanism that enables the Interactor to leak comes down to the `Presenter` implementation and how it interacts with the view during its lifecycle. Not all leaks can be avoided by the presenter (see library leaks), but it should always be first line of defense. 

#### Interactor leaks via Callback
- Work is executed on a worker thread still holds reference to enclosing object.

#### Interactor leaks via Runnable
- Executed on a new Thread with no escape clause.
- Runnable executed on worker thread still holds reference to enclosing object.

#### Interactor leaks via RX ([ReactiveX/Android](https://github.com/ReactiveX/RxAndroid)) 
- [CompositeDisposable](https://github.com/ReactiveX/RxAndroid/blob/b6dc96c80cd56d2a6b6dc6163d8f05a0c39ed557/sample-app/src/main/java/io/reactivex/rxjava3/android/samples/MainActivity.java) is used but worker thread still holds reference to enclosing object.
  - `CompositeDisposable.clear()` is called but the `Disposable`s themselves have implicit reference to enclosing `this` via a lambda implementation.
 
For example, `io.reactivex.rxjava3.internal.observers.LambdaObserver`:

```

    final Consumer<? super T> onNext;
    final Consumer<? super Throwable> onError;
    final Action onComplete;
    final Consumer<? super Disposable> onSubscribe;

    public LambdaObserver(Consumer<? super T> onNext, Consumer<? super Throwable> onError,
            Action onComplete,
            Consumer<? super Disposable> onSubscribe) {
        super();
        this.onNext = onNext;
        this.onError = onError;
        this.onComplete = onComplete;
        this.onSubscribe = onSubscribe;
    }

    @Override
    public void onSubscribe(Disposable d) {
        if (DisposableHelper.setOnce(this, d)) {
            try {
                onSubscribe.accept(this);
            } catch (Throwable ex) {
                Exceptions.throwIfFatal(ex);
                d.dispose();
                onError(ex);
            }
        }
    }

//[...]

```

when used like this:  
`observable.subscribe{ next: Any -> {}, error : Throwable -> {} }`

# Testing
Outlined below are two methods that can be used to test the different leak scenarios. 

## Instrumented test (Using LeakCanary and FragmentScenario)
Execute tests from `MVPMemoryLeak/app/src/androidTest/java/com/drawingboardapps/memoryleak/mvp/ui/mvp/fragment/FragmentLeakTest.kt`

![screenshot of AndroidStudio executing instrumented test do detect memeory leak using LeakCanary](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/testmemoryleak.png?raw=true)

LeakCanary can watch the references for us using @FailTestOnLeak annotation. 
For that we need:
- `testInstrumentationRunnerArgument "listener", "leakcanary.FailTestOnLeakRunListener"`
- `androidTestImplementation "com.squareup.leakcanary:leakcanary-android-instrumentation:$leakCanaryVersion"`


## Manually (Using [LeakCanary](https://github.com/square/leakcanary)) 
To test a leak scenario, select a leak from the list:

![screenshot of listview showing leak options](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/list.png?raw=true)

Press this button 5-10 times (LeakCanary will reset/ignore its ref watcher if < 5 are detected):

![screenshot of cause leak button](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/leakbutton.png?raw=true)

If a leak is found it will trigger LeakCanary:

![screenshot of leakcanary catching the leak](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/leakcanary.png?raw=true)
![screenshot of leakcanary catching the leak](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/leakcanary2.png?raw=true)


***
## Shout-Outs
Inspiration for this project drawn from:

- [Marcos Holgado](http://www.marcosholgado.com/) via [ProAndroidDev](https://proandroiddev.com/) posts:
  - [Detecting Memory Leaks In Your Instrumentation Tests Using LeakCanary](https://proandroiddev.com/detecting-memory-leaks-in-your-instrumentation-tests-using-leakcanary-1268e911d5ce)
  - [How kotlin Helps You Avoid Memory Leaks](https://proandroiddev.com/how-kotlin-helps-you-avoid-memory-leaks-e2680cf6e71e)

- The [MindOrks](https://mindorks.com) Open Source Project:
  - [MVP Architecture](https://github.com/MindorksOpenSource/android-mvp-architecture)

## Components
Components used in this project include (but not limited to):

- Square's [LeakCanary](https://square.github.io/leakcanary/)

- Android's [FragmentScenario](https://developer.android.com/training/basics/fragments/testing)

- Android's [Espresso](https://developer.android.com/training/testing/espresso)