A `Stage.Component` can be used to attach behavior to a stage. It might be helpful to think about it as a View presenter class. The `Stage.Component` receives lifecycle callbacks from its Stage. You can use these callbacks to attach some behavior to the view after it is attached to its container and perform cleanup before it is removed

#####An example Stage.Component

The [previous example](The-Stage-class) includes a `DrawerLockingComponent `, which locks the navigation drawer while the dialog is active. Although this particular Stage only has a single Component, it is easy to include multiple components in a Stage. Ideally, each component should be responsible for a small, well-defined chunk of logic: for example, binding click listeners, making a network call, or creating an animation.

```java
public class DrawerLockingComponent implements Stage.Component {

    private final DrawerPresenter drawer;

    public DrawerLockingComponent(DrawerPresenter drawer) {
        this.drawer = drawer;
    }

    @Override
    public void afterSetUp(Context context, Stage stage, boolean isInitializing) {
        drawer.setLocked(true);
    }

    @Override
    public void beforeTearDown(Context context, Stage stage, boolean isFinishing) {
        drawer.setLocked(false);
    }
}
```

{- **NEXT:** [The Flow plugin](The-Flow-plugin) -}