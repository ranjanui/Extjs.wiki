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

### Ext.define - Used to define a class
```

```