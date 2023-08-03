# Welcome to the DI-wiht-Hilt wiki!

Hilt is a dependency injection library for Android that reduces the boilerplate of doing manual dependency injection in your project [1,2].

Hilt provides a standard way to use DI in your application by providing containers for every Android class in your project and managing their lifecycles automatically. Hilt is built on top of the popular DI library [Dagger](https://developer.android.com/training/dependency-injection/dagger-basics) to benefit from the compile-time correctness, runtime performance, scalability, and [Android Studio support](https://medium.com/androiddevelopers/dagger-navigation-support-in-android-studio-49aa5d149ec9) that Dagger provides. For more information, see [Hilt and Dagger](https://developer.android.com/training/dependency-injection/hilt-android#hilt-and-dagger).

In this repository, I would like to implement the simple android app with Hilt to communicate with a micro service.


#adding dependencies
refer the 'Adding dependencies' session.
TL'DR, 
1. add hilt-android-gradle-plugin to the build.gradle (root gradle)
2. add revelent dependencies in the app/build.gradle


## Hilt Annotations

Current Hilt annotations for Android app & components.
- @HiltAndroidApp: Application
- @HiltViewModel: ViewModel
- @AndroidEntryPoint: Activity, Fragment, View, Service, BroadcastReceiver

### Hilt application class
- @HiltAndroidApp: for triggering Hilt's code generation. So, all applicatinos that use the HILT should contain an Application class that is annotated with this

### Inject dependencies into classes
- @AndroidEntryPoint: for Android classes when the application has an application-level annotation, @HiltAndroidApp.

### Annotation for binding
The 'Constructor injection' is one of example of binding information to Hilt.

### Hilt modules
- @Module: In case of interface or external library cannot be constructor-injected. instead of, you can use the Hilt module with this annotation.
- @InstallIn: to tell hilt which Android class each module will be userd for installed in.

### Inject interface instances with @Binds
The @Binds annotation tells Hilt which implementation to use when it needs to provide an instance of an interface.
The annotated function provides the following information to Hilt:
- The function return type tells Hilt what interface the function provides instances of.
- The function parameter tells Hilt which implementation to provide.

```     
interface AnalyticsService {
  fun analyticsMethods()
}

// Constructor-injected, because Hilt needs to know how to
// provide instances of AnalyticsServiceImpl, too.

class AnalyticsServiceImpl @Inject constructor(
  ...
) : AnalyticsService { ... }

@Module
@InstallIn(ActivityComponent::class)
abstract class AnalyticsModule {

  @Binds
  abstract fun bindAnalyticsService(
    analyticsServiceImpl: AnalyticsServiceImpl
  ): AnalyticsService
}
``` 

### Inject instances with @Provides
The annotated function supplies the following information to Hilt:
- The function return type tells Hilt what type the function provides instances of.
- The function parameters tell Hilt the dependencies of the corresponding type.
- The function body tells Hilt how to provide an instance of the corresponding type. Hilt executes the function body every time it needs to provide an instance of that type.



# # ****references****
[1] https://developer.android.com/training/dependency-injection
[2] https://developer.android.com/training/dependency-injection/hilt-android
