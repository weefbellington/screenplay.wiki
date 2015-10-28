The Stage is the core of the Screenplay navigation flow. Its responsibilities are very narrow: a Stage's main role is detaching and attaching view from its parent. Stages are lightweight and shouldn't include a lot of code -- it's the Components that do the heavy lifting, applying business logic when a Stage pushed or popped from the stack.

#####The Stage lifecycle 

The Stage has only a few responsibilities: creating a View (`Stage#setUp`), destroying a View (`Stage#tearDown`) and getting the current view (`Stage#getView`).

A Stage's lifecycle is easy to understand. For an incoming Stage, setup happens in three discrete phases:

1. The `Stage` creates its View, which is attached to a parent ViewGroup
2. Each [Stage.Component](The-Stage.Component-class) is notified of initialization
3. A [Stage.Rigger](The-Stage.Rigger-class) plays animations between the incoming and outgoing Stage.

For an outgoing Stage, teardown is the reverse of setup:

1. A [Stage.Rigger](The-Stage.Rigger-class) plays an animation between the incoming and outgoing Stage
2. Each [Stage.Component](The-Stage.Component-class) is notified of teardown
3. The `Stage` removes its View, which is detached from the parent ViewGroup

#####An example Stage

The following is an example Stage, which extends the `XmlStage` class. It provides a layout ID, which is used to inflate the View. It also provides a `Rigger`, which is used to animate the transition between Stages.

```java
public class ExampleStage extends XmlStage {

    private final Rigger rigger = new CrossfadeRigger();;

    public ExampleStage(DrawerPresenter drawer) {
        addComponent(new DrawerLockingComponent(drawer));
    }
    @Override
    public int getLayoutId() {
        return R.layout.example_stage;
    }
    @Override
    public Rigger getRigger() {
        return rigger;
    }
}
```

##### Regular and modal Stages

Normally, after a new Stage is pushed onto the stack, the old Stage's View is detached from its parent View to free up memory.

With a modal Stage, the old Stages's view remains attached to the parent. Multiple Stages may be layered in this way. To make a Stage modal, override `Stage#isModal` to return `true`. Here is an example of a modal Stage:

```java
public class DialogStage extends XmlStage {

    private final Rigger rigger;

    public DialogStage(Context context) {
        this.rigger = new PopupRigger(context);
    }
    @Override
    public boolean isModal() {
        return true;
    }
    @Override
    public int getLayoutId() {
        return R.layout.dialog_stage;
    }
    @Override
    public Rigger getRigger() {
        return transformer;
    }
}
```

{- **NEXT:** [The Stage.Rigger class](The-Stage.Rigger-class) -}
