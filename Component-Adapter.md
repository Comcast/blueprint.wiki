The ComponentAdapter is a RecyclerView adapter that automates creating the Component ViewHolders, binding and presenting them.  The ComponentAdapter is completely automated, so in most cases you shouldn't need to interact with or override any of its functionality, but you can if you want to.  The article's purpose is simply to describe how it works.  

If you read the [Registering Components](https://github.comcast.com/Android/recyclerview-mvp/wiki/Registering-Components) article, you already know that your ComponentView and DefaultPresenter are registered with the AppComponentRegistry.  Through this association the ComponentRegistry can help automate some of the work of adding and presenting Components in the Adapter.

# Adding Components

There are two basic ways to build Components -- with a presenter, or without one.  First, you can provide your own presenter instance when you build a component instance, and the ComponentAdapter will use that presenter to present that component every time.  You can also build a Component and omit the presenter.  In this case, the ComponentAdapter will ask the ComponentRegistry for the default presenter every time your ComponentView is bound.  You can specify the default presenter (using the @DefaultPresenter annotation) for a ComponentView, and then add a component to the adapter without a presenter instance.  If you don't specify a presenter in a Component, and also fail to register a default presenter for that Component's View, the adapter will throw an ```IllegalStateException``` when you try to add the Component.

# Presenting Components

When the Adapter's ```onCreatViewHolder``` function is called, it queries the ComponentRegistry for the ComponentView that corresponds to the viewType.  The ComponentRegistry creates an instance of that ComponentView, which in turn is used to create the ViewHolder:

```Kotlin
override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerView.ViewHolder {
        val componentView = componentRegistry.getComponentView(viewType) ?:
                throw IllegalStateException("No ComponentView registered for type " + viewType)

        return componentView.onCreateViewHolder(parent)
    }
```
Using this system, everything the adapter needs to create, bind and present Components is specified either in the Component itself, or in cooperation with the ComponentRegistry.  You will never need to write a RecyclerView adapter to use Blueprint.


