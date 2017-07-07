# Introduction
* ExtJS stand for Extended JavaScript
* It is a JavaScript framework and product of sencha which is based on YUI.
* For building web applications with cross browser functionality
* Another product of sencha, sencha touch is used for mobile applications.
* Ext JS is based on MVC/ MVVM architecture. 
* The latest version of Ext JS 6 is a single platform which can be used for both desktop and mobile application without having different code for different platform.

### History
|Version|Description|
|--|--|
|ExtJS 1.1|Developed by Jack Slocum in 2006. It was a set of utility classes which is an extension of YUI. He named the library as YUI-ext.|
|ExtJS 2.0|Released in 2007. This version had new API documentation for desktop Application with limited features. This version doesn’t had backward compatibility with previous version of Ext JS.|
|ExtJS 3.0| Released in 2009. This version added new features as chart and list view but at the cost of speed. It had backwards compatible with version 2.0.|
|ExtJs 4.0|Released in 2011. It had the complete revised structure which followed by MVC architecture and a speedy application.|
|ExtJs 5.0|Released in 2014. The major change in this release was to change the MVC architecture to MVVM architecture. It includes the ability to build desktop apps on touch-enabled devices, two-way data binding, responsive layouts and many more features.|
|ExtJs 6.0|Merges the Ext JS (for desktop application) and sencha touch (for mobile application) framework.|

### Naming convention
* class name: start with uppercase followed by camel case - StudentClass
* method name: start with lowercase followed by camel case - doSomething
* variable name: start with lower case followed by camel case
* constant name: upper case: COUNT
* property name: start with lower case followed by camel case

### Project Structure
JavaScript
--App Folder
----Controller
------Contoller.js
----Model
------Model.js
----Store
------Store.js
----View
------View.js
----Utils
------Utils.js
----app.js

* app.js - Entry point
* controller.js - control of the application, all of the listener, it has the path defined for store, view, model, require, mixins.
* view.js - contains the interface part of the application which shows up to the user. Ext JS uses various UI rich views which can be extended and customized here according to the requirement
* store.js - contains the data locally cached which is to be rendered on view with the help of model objects. Store fetches the data using proxies which has the path defined for services to fetch the backend data.
* model.js - It contains the objects which binds the store data to view. It has mapping of backend data objects to the view dataIndex. The data is fetched with the help of store.
* not included in MVC architecture but a best practice to use to make the code clean, less complex more readable. We can write methods in this file and call them in controller or view renderer where ever required. It is helpful for code reusability purpose as well.

### First program
```
Ext.onReady(function() {
  Ext.create('Ext.Panel', {
    renderTo: 'helloWorldPanel',
    height: 200,
    width: 600,
    title: 'Hello world',
    html: 'First Ext JS Hello World Program'
  });
});

<div id="helloWorldPanel"></div>
```
* Ext.onReady() - method will be called once the Ext JS is ready to render the Ext JS elements.
* Ext.create() - method is used to create object in Ext JS here we are creating an object of simple panel class Ext.Panel.
* Ext.Panel - is the predefined class in Ext JS for creating a panel. Every Ext JS class has different properties to perform some basic functionalities.
 - renderTo - target element where this panel is going to be render
 - height - height of the panel
 - width - width of the panel
 - title - title to the panel
 - html - content to be shown in panel



### Ext.define - Used to define a class
* Syntax: Ext.define(class name, class members/properties, callback function);
* Class name is the name of class according to app structure e.g. appName.folderName.ClassName -> studentApp.view.StudentView.
* Class properties/members - which define the behavior of class.
* Callback function is optional. It is called when the class has loaded properly.
```
Ext.define(studentApp.view.StudentDeatilsGrid, {
   extend : 'Ext.grid.GridPanel',
   id : 'studentsDetailsGrid',
   store : 'StudentsDetailsGridStore',
   renderTo : 'studentsDetailsRenderDiv',
   layout : 'fit',
   columns : [{
      text : 'Student Name',
      dataIndex : 'studentName'
   },{
      text : 'ID',
      dataIndex : 'studentId'
   },{
      text : 'Department',
      dataIndex : 'department'
   }]
});
```
* Creating object - 2 ways 
1. using new keyword
```
var studentObject = new student();
studentObject.getStudentName();
```

2. Using Ext.create()
```
Ext.create('Ext.Panel', {
   renderTo : 'helloWorldPanel',
   height : 100,
   width : 100,
   title : 'Hello world',
   html : 	'First Ext JS Hello World Program'		
});
```

* Inheritance - using functionality defined in class A into class B. can be done using two method
1. Using Ext.extend 
```
Ext.define(studentApp.view.StudentDetailsGrid, {
   extend : 'Ext.grid.GridPanel',
   ...
});
```

2. Using mixin 
```
mixins : {
   commons : 'DepartmentApp.utils.DepartmentUtils'
},
```

### Container
* where we can add other container or child components. These containers can have multiple layout to arrange the components in the containers. We can add or remove components from container and from its child elements. Ext.container.Container is the base class for all the containers in Ext JS.
* Component inside container
```
var component1 = Ext.create('Ext.Component', {
  html:'First Component'
});
Ext.create('Ext.container.Container', {
 renderTo: Ext.getBody(), //or renderTo: Ext.getElementById('helloWorldPanel') for custom element
 items: [component1]
});
```
```
Ext.onReady(function () {
  var component1 = Ext.create('Ext.Component', {
    html:'First Component'
  });

  var component2 = Ext.create('Ext.Component', {
    html: 'Second Component'
  });

  var component3 = Ext.create('Ext.Component', {
    html: 'Third Component'
  });

  Ext.create('Ext.container.Container', {
    renderTo: Ext.getBody(),
    title: 'Container',
    border: 1,
    width: '50%',
    style: {borderStyle: 'solid', borderWidth: '2px' },
    items: [component1, component2,  component3]
  });
});
```

* Container inside container
```
var container = Ext.create('Ext.container.Container', {
  items: [component3, component4]
});
Ext.create('Ext.container.Container', {
  renderTo: Ext.getBody(),
  items: [container]
});
```
```
Ext.onReady(function () {
var component1 = Ext.create('Ext.Component', {
	html:'First Component'
 });

 var component2 = Ext.create('Ext.Component', {
	html: 'Second Component'
 });

 var component3 = Ext.create('Ext.Component', {
	html: 'Third Component'
 });

 var component4 = Ext.create('Ext.Component', {
	html: 'Fourth Component'
 });

 var container = Ext.create('Ext.container.Container', {
	style: {borderStyle: 'solid', borderWidth: '2px' },
	width: '50%',
	items: [component3, component4]
 });

 Ext.create('Ext.container.Container', {
	renderTo: Ext.getBody(),
	title: 'Container',
	border: 1,
	width: '50%',
	style: {borderStyle: 'solid', borderWidth: '2px' },
	items: [component1, component2,  container]
 });
});
```

#### Types of container
1. Ext.panel.Panel - basic container which allows to add items in normal panel.
```
Ext.create('Ext.panel.Panel', {
   items: [child1, child2] // this way we can add differnt child elements to the container as container items.
});
```
```
Ext.onReady(function () {
  var childPanel1 = Ext.create('Ext.Panel', {
    html: 'First Panel'
  });

  var childPanel2 = Ext.create('Ext.Panel', {
    html: 'Another Panel'
  });

  Ext.create('Ext.panel.Panel', {
    renderTo: Ext.getBody(),
    width: 100,
    height : 100,
    border : true,
    frame : true,
    items: [ childPanel1, childPanel2 ]
  });
});
```
2. Ext.form.Panel
3. Ext.tab.Panel
4. Ext.container.Viewport

### Layout
* a way in which the elements are arranged in container, this could be horzontal, vertical, any other
1. Abosolute
```
Ext.onReady(function() {
         Ext.create('Ext.container.Container', {
            renderTo: Ext.getBody(),
            layout: 'absolute' ,
            items: [{
               title: 'Panel 1',
               x: 50,
               y: 50,
               html: 'Positioned at x:50, y:50',
               width: 500,
               height: 100
            },{
               title: 'Panel 2',
               x: 100,
               y: 95,
               html: 'Positioned at x:100, y:95',
               width: 500,
               height: 100
            }]
         });
      });
```

2. Accordian
```
Ext.onReady(function() {
         Ext.create('Ext.container.Container', {
            renderTo : Ext.getBody(),
            layout : 'accordion' ,
            width : 600,
            items : [{
               title : 'Panel 1',
               html : 'Panel 1 html content'
            },{
               title : 'Panel 2',
               html : 'Panel 2 html content'
            },{
               title : 'Panel 3',
               html : 'Panel 3 html content'
            },{
               title : 'Panel 4',
               html : 'Panel 4 html content'
            },{
               title : 'Panel 5',
               html : 'Panel 5 html content'
            }]
         });
      });
```

3. Anchor layout - size of child based on container size
```
     Ext.onReady(function() {
         Ext.create('Ext.container.Container', {
            renderTo : Ext.getBody(),
            layout : 'anchor' ,
            width : 600,
            items : [{
               title : 'Panel 1',
               html : 'panel 1',
               height : 100,
               anchor : '50%'
            },{
               title : 'Panel 2',
               html : 'panel 2',
               height : 100,
               anchor : '100%'
            },{
               title : 'Panel 3',
               html : 'panel 3',
               height : 100,
               anchor : '-100'
            },{
               title : 'Panel 4',
               html : 'panel 4',
               anchor : '-70, 500'
            }]
         });
      });
```

4. Border layout
```
Ext.onReady(function() {
         Ext.create('Ext.panel.Panel', {
            renderTo: Ext.getBody(),
            height: 300,
            width: 600,
            layout:'border',
            defaults: {
               collapsible: true,
               split: true,
               bodyStyle: 'padding:15px'
            },
            items: [{
               title: 'Panel1',
               region:'west',
               html: 'This is Panel 1'
            },{
               title: 'Panel2',
               region:'center',
               html: 'This is Panel 2'
            },{
               title: 'Panel3',
               region: 'south',
               html: 'This is Panel 3'
            },{
               title: 'Panel4',
               region: 'east',
               html: 'This is Panel 4'
            },{
               title: 'Panel5',
               region: 'north',
               html: 'This is Panel 5'
            }]
         });
      });
```

5. Auto
```
Ext.onReady(function() {
         Ext.create('Ext.container.Container', {
            renderTo : Ext.getBody(),
            layout : 'auto',
            width : 600,
            items : [{
               title: 'First Component',
               html : 'This is First Component'
            },{ 
               title: 'Second Component',
               html : 'This is Second Component'
            },{ 
               title: 'Third Component',
               html : 'This is Third Component' 
            },{ 
               title: 'Fourth Component',
               html : 'This is Fourth Component'
            }]
         });
      });
```

6. card(tabPanel)
```
Ext.onReady(function() {
         Ext.create('Ext.tab.Panel', {
            renderTo: Ext.getBody(),
            requires: ['Ext.layout.container.Card'],
            xtype: 'layout-cardtabs',
            width: 600,
            height: 200,
            items:[{
               title: 'Tab 1',
               html:   'This is first tab.'
            },{
               title: 'Tab 2',
               html: 'This is second tab.'
            },{
               title: 'Tab 3',
               html: 'This is third tab.'
            }]
         });
      });
```
7. card(wizard)
```

```
8. fit
9. table
10. vbox
11. hbox

### Component
* grid
* form 
* message box
* tooltip
* window
* html editor
* progressbar

### Ext.MessageBox
* Ext.MessageBox.alert('Alert box', 'Button is clicked'); 
* Ext.MessageBox.confirm('Alert box', 'Button is clicked'); 
* Ext.MessageBox.prompt('Alert box', 'Button is clicked'); 

### Events
* Methods of using event
1. Builtin event
2. Attaching event later
3. Custom Events
* Ext JS provides listener property for writing events and custom events in Ext JS files.

### Ext.data


//methods
Ext.get('tag2')
Ext.getElementById('someId')
Ext.defer

