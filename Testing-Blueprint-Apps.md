Blueprint apps can be unit tested with a fine degree of granularity.  This is because each Component represents an atomic, self-contained piece which can be tested, and the larger Screen container can also be tested, independently.

# Screens

Testing a Screen is simply a matter of verifying that the correct Components are added (or not added) in response to the presence of different combinations of data in the model.  Testing the Screen in a Blueprint app has very little to do with the  actual views being displayed -- that's a job for Components.  The simple fact that the correct Components are present in the correct order comprises an exhaustive test of a Screen.

# Components

Unit Testing Components is where Blueprint's real value starts to become apparent.  Since each Component has its own Model, View and Presenter, it can be tested once and then used in the app many times, without needing additional testing.  Each Component can be setup with mocked data, and the presenter can be exercised to ensure that business logic executes correctly.  

By testing Components for business logic, and Screens for the simple conglomeration of Components, Unit Tests are separated into smaller logical pieces which can yield much greater code coverage overall with much less work.