## File name: Controller.cs

**Controller Class:**
This is the main application controller. It controls the flow and state of the application.
Once created, it will setup the app with the default main menu and color settings.

**ShowMainMenu():**
Clears the current View and makes the application return to the Main Menu.

```javascript
public void ShowMainMenu()
        {
            Menu mainMenu = new Menu(this, "Main Menu");

            // Show options if user isn't logged in.
            if(CurrentUser == null)
            {
                mainMenu.AddMenuOption("Register New Account", new Action(ShowRegistationScreen));
                mainMenu.AddMenuOption("Login with existing account", new Action(ShowLoginScreen));
            }
            // Show options if user is logged in.
            else
            {
                mainMenu.AddMenuOption("View Current Movies", new Action(ViewMovies));
                mainMenu.AddMenuOption("View account information", new Action(ViewUserInfo));
                mainMenu.AddMenuOption("Change account information", new Action(ChangeUserInfo));
                mainMenu.AddMenuOption("Log out", new Action(LogOut));
            }
            
            //Always show those options
            mainMenu.AddMenuOption("About", new Action(About));
            mainMenu.AddMenuOption("Exit", new Action(CloseApp));

            SwitchView(mainMenu);
        }
```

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