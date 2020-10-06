Welcome to the MVPMemoryLeak wiki!


# MVP Architecture 
The purpose of this repository is to demonstrate different types of leaks common to Android MVP architecture.
It will attempt to find solutions to the causes outlined here as well. 
Here you will also find ways to test for leaks without having to break out the profiler or stumble upon leaks manually. 

## Presenter - Aware of how to do perform work and display results 
- Presenter is passed a ViewInterface that is implemented in the Fragment.
- Presenter has view declared as either `val` or `var` 
- As such, `Presenter.destory()` either nulls the view or does not. 

## Interactor - Encapsulates the logic that performs some work
- Does work and notifies the caller via specified interface
- Generally unaware of the concurrency details around notifying the caller. 
- `Interactor.destroy()` should apply only to its domain but not guaranteed to work "as expected" either.
- The interactor may also interact with libraries which have unknown behavior. Therefore, the responsibility of not leaking the view is out of scope for this type of object, i.e. it is not concerned with de-referencing the view.


Interactor can cause a leak in a few different ways but ultimately it comes down to the Presenter implementation and how it interacts with the view during its lifecycle.

#### Callback
- Work is executed on a worker thread still holds reference to enclosing object.

#### Runnable
- Executed on a new Thread with no escape clause.
- Runnable executed on worker thread still holds reference to enclosing object.

### RX
- CompositeDisposable is used but worker thread still holds reference to enclosing object.

## Testing
Outlined below are two methods that can be used to test the different leak scenarios. 

### Instrumented test (Using LeakCanary and FragmentScenario)
Execute tests from `MVPMemoryLeak/app/src/androidTest/java/com/drawingboardapps/memoryleak/mvp/ui/mvp/fragment/FragmentLeakTest.kt`

![screenshot of AndroidStudio executing instrumented test do detect memeory leak using LeakCanary](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/testmemoryleak.png?raw=true)

LeakCanary can watch the references for us using @FailTestOnLeak annotation. 
For that we need:
- `testInstrumentationRunnerArgument "listener", "leakcanary.FailTestOnLeakRunListener"`
- `androidTestImplementation "com.squareup.leakcanary:leakcanary-android-instrumentation:$leakCanaryVersion"`


### Manually (Using LeakCanary)
To test a leak scenario, select a leak from the list:

![screenshot of listview showing leak options](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/list.png?raw=true)

Press this button 5-10 times:

![screenshot of cause leak button](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/leakbutton.png?raw=true)

If a leak is found it will trigger LeakCanary:

![screenshot of leakcanary catching the leak](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/leakcanary.png?raw=true)

![screenshot of leakcanary catching the leak](https://github.com/tricknology/MVPMemoryLeak/blob/master/screenshots/leakcanary2.png?raw=true)