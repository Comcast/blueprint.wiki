Work In Progress

Sometimes, a Component may need to communicate with the screen in order to change how the Screen looks.  For instance, a Component might offer the user the ability to remove it from the Screen.  Since the Component doesn't have any knowledge about the Screen or, in particular, the RecyclerView, the Component needs to be able to talk to the Screen.

That can happen through ComponentEvents.  In order to post and listen to ComponentEvents, the RMVP framework provides an event bus called the ComponentEventManager.  The ComponentEventManager maintains a list of listeners, and when events are posted to it, it notifies all of it's listeners.  Components post ComponentEvents to the bus, and ScreenViews can listen for and handle them.

In order to make this easier to implement, the framework also includes an EventHandlingScreenView class.  If a Screen needs to receive messages from its Components, instead of a ScreenView, the Screen should employ an EventHandlingScreenView.  The EventHandlingScreenView has a handle to the ComponentEventManager, and provides a resume() and pause() method for Screens to call (from onResume() and onPause()) to register and unregister for events, respectively.

In addition, EventHandlingScreenViews automatically pass their events to an EventHandlingScreenPresenter, which provides APIs 