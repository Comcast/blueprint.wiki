Sometimes we need ComponentViews to do additional work when they are bound.  We might need to set some TextView text or setup a user interaction that we're expecting.  With the generated ComponentView base classes, this is achieved through the use of a **ComponentViewBinder**.  

Below is the ComponentView from the last page, modified with a View Binder:

```Kotlin
@ComponentViewClass(viewHolderClass = DataItemViewHolder::class)
class DataItemView : DataItemViewBase() {
    fun setData(data: String) {
        viewHolder.textView.text = data
    }
}

@ComponentViewHolder(viewType = R.layout.data_item_view)
class DataItemViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
    val textView: TextView = itemView.findViewById(R.id.data) as TextView
}

@ComponentViewHolderBinder
class DataItemViewBinder : ComponentViewBinder<DataItemViewHolder> {
    override fun bind(componentPresenter: ComponentPresenter, componentView: ComponentView<out DataItemViewHolder>, viewHolder: DataItemViewHolder, position: Int) {
        viewHolder.itemView.setOnClickListener({
            componentPresenter.onComponentClicked(componentView, position)
        })
    }
}
```

Notice that the binder in this example is being used to set a click listener on the itemView of the ComponentView's ViewHolder, and that click listener calls through to the ComponentPresenter's onComponentClicked function.

This view could easily contain other buttons, edit texts, or other interactable elements that need to have interactions defined, and those can all be setup in the bind() function of the ComponentViewBinder.  However, since this particular bind() is so simple, and so common, you can include an annotation that will generate it for you.  So, if you have a Component whose sole interaction is that it's clickable, we can replace the above with:

```Kotlin
@ClickableComponentBinder
@ComponentViewClass(viewHolderClass = DataItemViewHolder::class)
class DataItemView : DataItemViewBase() {
    fun setData(data: String) {
        viewHolder.textView.text = data
    }
}

@ComponentViewHolder(viewType = R.layout.data_item_view)
class DataItemViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
    val textView: TextView = itemView.findViewById(R.id.data) as TextView
}
```

Here we're using the @ClickableComponentBinder annotation to autogenerate our ComponentViewBinder.