The application is built following the MVC (Model-View-Controller) architecture, which is a pattern that organizes the code into three interconnected parts, making the project more readable, maintainable and robust. Below the list of the application modules with their classes diagrams:  
  
1.“app.js”  
Main Application module

2.“store.js” :  
The *database management system* of the app, using the browser local storage.

3.“model.js”
The *Model* in the app MVC, it is a dynamic data structure and works as intermediate between the logic and the storage.

4.“template.js”:
This module is used by the View to build the interface in html.

5.“view.js”:
The View in the app MVC, it is responsible of the visible part of the app, displaying data and getting user interactions.

6.“helper.js”
This module is a library of methods used globally by the other app modules.

7.“controller.js”:
The Controller in the app MVC, it holds the logic of the app, handling user input transferring commands to the model and the view.