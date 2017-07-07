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
* 


### Ext.define - Used to define a class
```

```