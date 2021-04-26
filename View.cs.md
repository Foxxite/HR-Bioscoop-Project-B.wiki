## File name: Controller.cs

**View Class:** 
Base View Class. Define default behavior for any view.

Parameter name:
* Controller
Reference to the application controller.

Parameter name:
* Title
Title of view.

Parameter name:
* SubTitle
Sub title of view.

Parameter name:
* PermLevel
Permission level needed to view View, default 0 (everyone).

**Render():**
The Views render behavior.

**DrawTitleBar():**
Draw's the views title bar.

**CanView():**
Determines if the user has the permission to view. Parameter name: User. The user you want to check the permission of.
True if user can view, else False.

**ShowPermError():**
Waiting for user class to be implemented...

**WordWrap():**
Write a long string pretty to the console. Parameter name: Paragraph