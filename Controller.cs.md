## File name: Controller.cs

**Controller Class:**
This is the main application controller. It controls the flow and state of the application.
Once created, it will setup the app with the default main menu and color settings.

**ShowMainMenu():**
Clears the current View and makes the application return to the Main Menu.

```javascript
Controller.ShowMainMenu();
```

**SwitchView(View newView):**
Clears the current View and makes the application show the supplied View.
Parameter name: "newView". This is the View to use.

```javascript
Controller.SwitchView(filename);
```

**ClearScreen():**
Removes all content from the window.
Will be called when a view is about to be switched.
This operation can not be undone, only call when you absolutely need to clear the screen.

```javascript
Controller.ClearScreen();
```

**About():**
Shows a crude about message.

```javascript
Controller.About();
```

**CloseApp():**
Closes the app.

```javascript
Controller.CloseApp();
```

**LogOut():**
Log out the current user.

```javascript
Controller.LogOut();
```