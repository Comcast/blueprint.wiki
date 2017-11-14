A Component is a reusable set of objects which comprise a single atomic piece of a Blueprint screen.  Components are the building blocks of Screens.

Each Component has a corresponding ComponentModel, ComponentView and ComponentPresenter.  While a ScreenPresenter's job is  to present a screen by describing its Components, ComponentPresenters are meant to display the content of each ComponentView.  

ComponentViews will always contain a RecyclerView.ViewHolder, and instructions for creating and binding that ViewHolder to its Model data, via the ComponentPresenter.  Through its bindings, a ComponentView reports all interactions a user initiates with it to its ComponentPresenter for handling.  

Because many of the details about how a ComponentView will create and bind ViewHolders will be the same for most Components, several annotations are provided to help construct them.  