The application is built following the MVC (Model-View-Controller) architecture, which is a pattern that organizes the code into three interconnected parts, making the project more readable, maintainable and robust. Below the list of the application modules with their classes diagrams:  
  
## <a name="app"></a>[app.js](Module%20appjs)

<img align="right" src="./images/class-app.png"/>  
Main Application module  
  
<br>
<br>
  
## <a name="store"></a>[store.js](Module%20storejs.md)

<img align="right" src="./images/class-store.png"/>  
The *database management system* of the app, using the browser local storage.  
  
<br>
<br>
<br>
<br>
<br>
<br>

## <a name="model"></a>[model.js](Module%20model.js.md)

<img align="right" src="./images/class-model.png"/>  
The *Model* in the app MVC, it is a dynamic data structure and works as intermediate between the logic and the storage.  

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
 
## <a name="template"></a>[template.js](Module%20template.js.md)

<img align="right" src="./images/class-template.png"/>  
This module is used by the View to bclassld the interface in html.  
 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
  
## <a name="view"></a>[view.js](Module%20viewjs.md)

<img align="right" src="./images/class-view.png"/> 
The View in the app MVC, it is responsible of the visible part of the app, displaying data and getting user interactions.  
 
<br>
<br>
<br>
<br> 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
  
## <a name="helper"></a>[helper.js](Module%20helperjs.md)

<img align="right" src="./images/class-helper.png"/> 
This module is a library of methods used globally by the other app modules.  
 
<br>
<br>
<br>
<br> 
<br>
<br>
<br>
<br> 
   
  
## <a name="controller"></a>[controller.js](Module%20controllerjs.md)

<img align="right" src="./images/class-controller.png"/> 
The Controller in the app MVC, it holds the logic of the app, handling user input transferring commands to the model and the view.  
