A **Screen** is the most basic building block of a Blueprint app.  A Screen is a scrollable list of components, and is composed of a Model class, a ScreenView, and a ScreenPresenter.  

The basic function of a ScreenPresenter is to specify which Components make up the View.  It can builds lists of Components, or add them one at a time based on the information it gets from the Model data, and can change or rearrange Components at any time based on events like user interaction.

The ScreenView is the object which interacts with the RecyclerView that powers the Screen.  It provides APIs that instruct the RecyclerView about how to act when a ScreenPresenter wants to add, remove or change Components.  It has other APIs that represent common screen behaviors like showing and hiding a loading indicator, or showing an error presentation.  Since most interactions between ScreenViews and their RecyclerView will be the same, a default ScreenViewDelegate is provided, which expresses this functionality.  In this wiki, we will present the case where all ScreenViews delegate to the default ScreenViewDelegate for RecyclerView interactions, but clients have the ability to override all or any part of the ScreenViewDelegate-RecyclerView interactions, if they so choose.

A simple ScreenPresenter might be as simple as this:  

```Kotlin
class StaticScreenPresenter : ScreenPresenter<ScreenView> {
    var model: StaticScreenModel = StaticScreenModel()
    lateinit var screenView: ScreenView

    override fun attachView(screenView: ScreenView) {
        this.screenView = screenView
    }

    /**
     * Present the overall screen, by adding Components
     */
    override fun present() {
        val screenComponents = mutableListOf<Component>()
        screenComponents.add(Component(model.headerModel, AppComponentRegistry.HeaderView_VIEW_TYPE))
        model.dataItemModels.forEach {
            screenComponents.add(Component(it, AppComponentRegistry.DataItemView_VIEW_TYPE))
        }

        screenComponents.add(Component(model.footerModel, AppComponentRegistry.FooterView_VIEW_TYPE))
        screenView.updateComponents(screenComponents)
    }
}
```

Without knowing anything about Components, you can still see that the ScreenPresenter's entire job is to instantiate the Components it needs and add them to the ScreenView in the correct order.

You might notice that this screen adds the same components on every presentation and provides no mechanism for its Components to communicate back to it.  Later, we'll see how that kind of reporting is achieved through ComponentEvents.