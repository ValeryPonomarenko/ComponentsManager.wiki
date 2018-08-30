Bind the component to the Fragment is the same as [bind the component to the Activity](https://github.com/ValeryPonomarenko/ComponentsManager/wiki/Bind-to-the-Activity) class.

1. Implement the IHasComponent interface;
2. Override the createComponent method;
3. Override the getComponentKey method (if needed);
4. Bind the component to the fragment.
```kotlin
class FragmentA : Fragment(), IHasComponent {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        XInjectionManager.instance
            .bindComponent<FeatureAComponent>(this)
            .inject(this)
    }

    override fun createComponent(): FeatureAComponent = 
        DaggerFeatureAComponent.builder().build()
}
```