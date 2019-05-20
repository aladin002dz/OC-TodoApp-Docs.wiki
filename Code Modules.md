The application is built following the MVC (Model-View-Controller) architecture, which is a pattern that organizes the code into three interconnected parts, making the project more readable, maintainable and robust. Below the list of the application modules with their classes diagrams:  
  
1.“*app.js*”  
Main Application module  
![Class Diagram app.js](./images/class-app.png)  
  
2.“*store.js*”  
The *database management system* of the app, using the browser local storage.  
![Class Diagram store.js ](./images/class-store.png)  

<img style="float: right;" src="./images/class-store.png"  markdown="1"/>  
  
3.“*model.js*”  
The *Model* in the app MVC, it is a dynamic data structure and works as intermediate between the logic and the storage.  
![Class Diagram model.js](./images/class-model.png)  
  
4.“*template.js*”  
This module is used by the View to bclassld the interface in html.  
![Class Diagram template.js](./images/class-template.png)  
  
5.“*view.js*”  
The View in the app MVC, it is responsible of the visible part of the app, displaying data and getting user interactions.  
![Class Diagram view.js](./images/class-view.png)  
  
6.“*helper.js*”  
This module is a library of methods used globally by the other app modules.  
![Class Diagram helper.js](./images/class-helper.png)  
  
7.“*controller.js*”  
The Controller in the app MVC, it holds the logic of the app, handling user input transferring commands to the model and the view.  
![Class Diagram controller.js](./images/class-controller.png)  