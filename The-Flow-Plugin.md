The Flow plugin provides navigation and backstack support to Screenplay. We will only briefly touch on the features the Flow provides here; for more information, please refer to the [Flow documentation](https://github.com/square/flow).

#####Bootstrapping

If you're using with Flow plugin, a bit of configuration is required in your main Activity. First, you'll need to create your main Flow. To ensure that the Flow object survives configuration changes, you can put it in a singleton class, or you can parcel the history object and recreate your Flow with each configuration change. We'll take the former approach here:

```java
public class SampleApplication extends Application {

    private final Flow flow = new Flow(Backstack.single(new HomeStage()));
    private static SampleApplication application;

    public void onCreate() { application = this; }

    public static SampleApplication getInstance()       { return application; }
    public static Flow getFlow()                        { return getInstance().flow; }
}
```

(creating a static variable on your Application has the advantage of simplicity, but for a better approach, consider using a dependency injection library such as [Dagger](http://square.github.io/dagger/) to inject your Flow into classes that require it)

In the onCreate() method of your main Activity, create your `ScreenplayDispatcher` object and bind it to your container view. All Stages will be inflated into the container view:

```java
public class MainActivity extends Activity {

    private Flow flow;
    private ScreenplayDispatcher dispatcher;

    @Override
    protected void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);

        setContentView(R.layout.activity_main);
        RelativeLayout container = (RelativeLayout) findViewById(R.id.main);

        flow = SampleApplication.getMainFlow();
        dispatcher = new ScreenplayDispatcher(this, container);
        dispatcher.setUp(flow);
    }
}
```

#####Handling Activity lifecycle events

1. When the Activity is destroyed, you must call `ScreenplayDispatcher#tearDown`. This performs cleanup actions such as calling `Screenplay#tearDownVisibleStages`, ensuring that your components receive the correct callbacks.
2. Override onBackPressed to route back button to the dispatcher:
```
public class MainActivity extends Activity {

    @Override public void onBackPressed() {
        if (!dispatcher.handleBackPressed()) {
            super.onBackPressed();
        }
    }
}
```

#####Navigation

The following provide a few examples Flow navigation with Screenplay.

```java
    flow.set(new DetailStage(data), Flow.Direction.FORWARD); // add a stage
    flow.set(new RootStage(), Flow.Direction.REPLACE);       // add a stage, make it the root
    flow.set(existingStage, Flow.Direction.BACK);            // pop to a stage
    flow.goBack();                                           // go back one stage
```

It's entirely possible to manage the backstack without using Flow, or to write your own navigation plugin. A call to `Screenplay#dispatch` will trigger a screenplay navigation event; see the [ScreenplayDispatcher](https://github.com/weefbellington/screenplay/blob/flow-plugin-library/flow-plugin/src/main/java/com/davidstemmer/flow/plugin/screenplay/ScreenplayDispatcher.java) class in the flow-plugin library for an example.

{-**NEXT:** [Odds and Ends](Odds-and-ends) -}