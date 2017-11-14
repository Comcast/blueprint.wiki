A ComponentView contains the RecyclerView.ViewHolder that represents a Component on the screen.

Developers can control every aspect of a ComponetView.  They can specify exactly how it is created and bound and what's inside its ViewHolder.  For instance:

```java
public class DataItemView implements ComponentView<DataItemViewHolder> {
  private DataItemViewHolder viewHolder;

  @NotNull
  @Override
  public DataItemViewHolder getViewHolder() {
    return viewHolder;
  }

  @NotNull
  @Override
  public void setViewHolder(DataItemViewHolder viewHolder) {
      this.viewHolder = viewHolder;
  }

  @NotNull
  @Override
  public DataItemViewHolder onCreateViewHolder(@NotNull ViewGroup parent) {
    android.view.View view = android.view.LayoutInflater.from(parent.getContext()).inflate(getViewType(), parent, false);
    return new com.xfinity.blueprint_sample.mvp.view.DataItemViewHolder(view);
  }

  @Override
  public void onBindViewHolder(@NotNull ComponentPresenter componentPresenter,
      @NotNull RecyclerView.ViewHolder viewHolder, @NotNull int position) {
    if (viewHolder instanceof com.xfinity.blueprint_sample.mvp.view.DataItemViewHolder) {
       this.viewHolder = (com.xfinity.blueprint_sample.mvp.view.DataItemViewHolder) viewHolder;
    } else {
       throw new IllegalArgumentException("You can only attach DataItemViewHolder to this view object");
    }

    //some additional binding code here
  }

  @Override
  public int getViewType() {
    return R.layout.data_item_view;
  }

  public void setData(data: String) {
      viewHolder.textView.text = data
  }

  class DataItemViewHolder extends RecyclerView.ViewHolder {
    private TextView textView;
    
    public DataItemViewHolder(View itemView) {
       super(itemView);
       textView = (TextView) itemView.findViewById(R.id.data)
    }
  }
}
```
However, given a ViewHolder and a layout id, we can generate most of that code for you.  Using the @ComponentViewClass and @ComponentViewHolder annotations, the above class can be reduced to:

```kotlin
@ComponentViewClass(viewHolderClass = DataItemViewHolder::class)
class DataItemView : DataItemViewBase() {
    fun setData(data: String) {
        viewHolder.textView.text = data
    }
}

@ComponentViewHolder(viewType = R.layout.data_item_view)
class DataItemViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
    val textView : TextView = itemView.findViewById(R.id.data) as TextView
}
```

The DataItemViewBase class that we're extending in the above (Kotlin) class is one that's generated for you by the Blueprint framework, based on the annotations.  Notice that, aside from the ViewHolder, the only function we still need to define for the DataItemView class is setData(), because it's the only one that's specific to its ViewHolder's contents. The elimination of all the ViewHolder boilerplate makes building a ComponentView incredibly fast and easy.

Next we'll talk about the mechanism the generated ComponentView base classes provide for clients to specify additional binding actions, the ComponentViewBinder