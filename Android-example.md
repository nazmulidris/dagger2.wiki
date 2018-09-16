# Android example

The Android example is just a port of the [[Complex Java Example]] to Android, with some minor modifications.

Here's a link to the [repo](https://github.com/nazmulidris/dagger2/tree/master/android).

## Field injection
The biggest change required for Android is that field injection is needed since Android components (Activity, Fragment, Service, etc) are created by the Android system itself, and this is the only way for Dagger to hook into the creation lifecycle, since constructors for Android components aren't available.

## Dagger 2 Component (interface) needs a method that accepts an Activity instance
Thus in `onCreate()` a method has to be called on the Dagger 2 component (that's almost identical to the one from the Complex Java example), so that Dagger 2 can populate all the fields marked with `@Inject`. In order to do this, an instance of the Android component (strongly typed) has to be passed to the Dagger 2 component. This is done by simply having a single line in the Dagger 2 Component class, which Dagger 2 will create the appropriate source code for. Note that if you have a Fragment, or a Service, you have to make a method declaration in the interface for each of these types.

## Dagger 2 Component changes
Here's the code that goes in the Dagger 2 Component.
```java
@Singleton
@Component(modules = {NetworkClientModule.class,
                      ServiceProviderModule.class,
                      UrlShortenServiceModule.class})
interface UrlShortenServiceComponent {

    UrlShortenService urlShortenService();

    void injectObjectsIntoFieldsOf(MainActivity activity); // <- Needed for Android
}
```

## Activity code
Here's the code that goes into the Activity that relies on objects created by the Dagger 2 Component.
```java
public class MainActivity extends AppCompatActivity {

    @Inject
    UrlShortenService service; // <- This is where Dagger 2 will make 
                               //    the injection of an object it
                               //    created into the field

    private TextView textOutput;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        loadComponent();
        setupUI();
    }

    private void loadComponent() {
        
        DaggerUrlShortenServiceComponent           // <- This is called while in onCreate()
                .create()                          //    and it allows the @Inject into the
                .injectObjectsIntoFieldsOf(this);  //    field above possible.
    }
    
    ...
}
```