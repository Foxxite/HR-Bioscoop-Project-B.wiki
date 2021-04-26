## File name: Controller.cs

**Controller Class:**
This is the main application controller. It controls the flow and state of the application.
Once created, it will setup the app with the default main menu and color settings.

**ShowMainMenu():**
Clears the current View and makes the application return to the Main Menu.

**SwitchView(View newView):**
Clears the current View and makes the application show the supplied View.
Parameter name: "newView". This is the View to use.

**ClearScreen():**
Removes all content from the window.
Will be called when a view is about to be switched.
This operation can not be undone, only call when you absolutely need to clear the screen.

**About():**
Shows a crude about message.

**CloseApp():**
Closes the app.

**LogOut():**
Log out the current user.