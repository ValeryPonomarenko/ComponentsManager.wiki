If you want to manage the component's lifecycle by yourself, you can do it by using the `bindComponentToCustomLifecycle<ComponentClass>(this)` method. Let's see how it works.

Implement the `IHasComponent` interface, override the `createComponent` and `getComponentKey` (if you want) methods, as usual.
```kotlin
class FragmentC : Fragment(), IHasComponent {

    //...code...

    override fun createComponent(): FeatureCComponent = 
        DaggerFeatureCComponent.builder().build()
}
```
After it you need to get the component itself and its lifecycle. You do it by calling the `bindComponentToCustomLifecycle<ComponentClass>(this)` method. This method returns a `StoredComponent<ComponentClass>` object that contains the **component** and its **lifecycle**.
```kotlin
data class StoredComponent<T>(
    val component: T,
    val lifecycle: IComponentLifecycle
)
```
```kotlin
class FragmentC : Fragment(), IHasComponent {

    //...code...
    private var storedComponent: StoredComponent<FeatureCComponent>? = null

    override fun onResume() {
        super.onResume()
        storedComponent = XInjectionManager.instance.bindComponentToCustomLifecycle<FeatureCComponent>(this)
        storedComponent?.component?.inject(this)
    }
    
    //...code...
}
```
It is up to you to store the `StoredComponent` in a variable or not. If you are not going to do it, you could get the `StoredComponent<FeatureCComponent>` object by calling the `bindComponentToCustomLifecycle<FeatureCComponent>(this)` method again. Your component will be stored in the local store until it will not be destroyed.

If it is time to destroy the component, just call the `lifecycle.destroy()` method of the `StoredComponent<T>` object and the component will be destroyed immediately.
```kotlin
class FragmentC : Fragment(), IHasComponent {

    //...code...

    private var storedComponent: StoredComponent<FeatureCComponent>? = null

    //...code...

    override fun onPause() {
        super.onPause()
        storedComponent?.lifecycle?.destroy()
        storedComponent = null
    }
   
    //...code...
}
```