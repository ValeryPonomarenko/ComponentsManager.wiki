It is **required** to bind the component to the application. If you don't bind the component to the Application, the library would not listen to the activity's or fragment's lifecycle, as a result, the components that were bound to this activities or fragments would not be destroyed.

Firstly, implement the `IHasComponent` interface in your Application class.

The method `createComponent` should return the dagger component.

Also, you can override the method `getComponentKey`, but it doesn't make any sense in this case.
```kotlin
class App : Application(), IHasComponent {
    //...code...
    override fun createComponent(): AppComponent = 
        DaggerAppComponent.builder().build()
}
```
Then you need to call the method `.bindComponent<ComponentClass>(this)`. The method checks whether the component exists in the local store or not.
* If the component doesn't exist in the local store, the library gets a component by calling the `createComponent` method of the owner and binds the component with the key that is provided by the `getComponentKey` method and finally returns the component.
* But if the component exists, the library just returns it.

Also, in this step, the library will register the lifecycle callbacks listener, so every component will be destroyed after the destruction of the owner.
```kotlin
class App : Application(), IHasComponent {

    override fun onCreate() {
        super.onCreate()
        XInjectionManager.instance
            .bindComponent<AppComponent>(this)
            .inject(this)
    }

    override fun createComponent(): AppComponent = 
        DaggerAppComponent.builder().build()
```
If you are using **AndroidX**, you must use the **XInjectionManager** from "com.github.valeryponomarenko.componentsmanager:androidx:LATEST_VERSION".

If you are using AppCompat (support library), you must use the **CompatInjectionManager** from "com.github.valeryponomarenko.componentsmanager:appcompat:LATEST_VERSION"