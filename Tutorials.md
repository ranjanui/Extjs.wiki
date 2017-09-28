http://hodgepodgers.github.io/ng-intl-tel-input/
http://www.mapfish.org/doc/tutorials/extjs.html
http://training.figleaf.com/tutorials/senchacomplete/chapter3/lesson3/4.cfm

EXTJS
===========================
[http://www.extjs-tutorial.com/extjs/custom-events-in-extjs](http://www.extjs-tutorial.com/extjs/custom-events-in-extjs)
ext-all: minified, no JSDoc, no console warnings
ext-all-debug: non-minified, with JSDoc, no console warnings
ext-all-dev: non-minified, with JSDoc, with console warnings

## Introduction
* used to create data-intensive HTML 5 applications using JavaScript
* Product of sencha
* IDE - Aptana Studio 3 -> spket plugin

#### Naming Convention
* class -> MyCustomClass
* method -> getDataMethod
* variable -> isGoodName
* properties -> SOME_PROPERTIES

#### Class System
* 300+ classes
* Ext -> Global singleton class, 78 methods, 59 properties, Ext.application(), Ext.apply(), Ext.create(), Ext.define(), Ext.getCmp(), Ext.override() etc
* All the classes namespace in Ext JS API starts with Ext
* Ext.Base -> Root of all classes created with Ext.define, building block of Ext classes, All classes in Ext inherits from Ext.Base, 
* Ext.ClassManager -> manages all classes, mapping from string class name to actual class object throughout the whole framework
* Ext.Loader -> 4+ 

##### Define New Class
* Ext.define() - 4, 5, 6
```
Ext.define((String)className, (Object)classMember, (Optional function)onClassCreatedCallback);	
```
* className - fully qualified class name, dot namespaced format
* classMember - collection of class memnber in key value pair
* onClassCreatedCallback - optional, called when all dependencies are of this class is ready, and the class itself is created

* Operation of Ext.define():
1. detect and create new namespace if required
2. Extends and existing class
3. Verified if the class is being extended has been defined.
4. returns Ext.Base Object

```
Ext.define('Student', {
  name: 'Ranjan',
  getName: function() {
    return "Student name is " + this.name;
  }, function() {
	alert("Object is created");
  }
});
```

##### Create an Object of a class
* In javascript -> new keyword
* In Extjs -> Ext.create()
```
var studentObj = Ext.create('Student');
studentObj.getName();
```

##### Constructor
* Using constructor property
```
//define class
Ext.define('Student', {
  name: "no name",
  getName: function() {
    return "Student Name is " + this.name;
  },
  constructor: function(stName) {
    if(stName) {
	  this.name = stName;
	}
  }
})

//create object 1.
var stObj1 = Ext.create('Student');
console.log(stObj1); //no name

//create object 2.
var stObj2 = Ext.create('Student', 'Ranjan');
console.log(stObj2); //Ranjan
stObj.name;// Ranjan
```

##### Private Member
* Use javascript closure to create private member
```
Ext.define('Student', function() {
  var name = "no name",
  return {
    constructor: function(name) {
	  this.name = name;
	},
	getName: function() {
	  return "Student name is " + this.name;
	}
  }
});

var stObj = Ext.create('Student', 'Ranjan');
console.log(stObj.getName); // Student name is Ranjan
stObj.name;// error
```

##### Static Member
* not instantiaetd, Directly accessed using class name
```
Ext.define('Define', {
  name: "no name",
  constructor: function(name) {
    if(name) {
	  this.name = name;
	}	
  },
  getName: function() {
    return "Student name is " + this.name;
  },
  statics: {
	getSchoolName: function() {
	  return "XYZ";
	}
  }
});

Student.getSchoolName(); // return XYZ
``` 

##### Inheritance
* Using extend keyword
```
//Person class
Ext.define('Person', {
  name: "no name",
  constructor: function(name) {
    if(name) {
	  this.name = name;
	}
  },
  getName: function() {
    return this.name;
  }
});

//Student class
Ext.define('Student', {
  extend: 'Person',
  schoolName: 'unknown',
  constructor: function(name, schoolName) {
    this.schoolName = schoolName || 'unknown';
	//call parent class constructor
	this.callParent(arguments);
  },
  getSchoolName: function() {
    return "My School name is " + this.schoolName;
  }
})

var st = Ext.create('Student', 'Ranjan', "Bharat Academy");
st.getName();
st.getSchoolName();
```

##### Mixin - 4+
* allows us to use functions of one class as a function of another class without inheritance.
*  defined using mixins keyword and specify value as a JSON object where name of a property should be name of the method which you want to use and the value of a property will be name of the class where the method is defined
```
Ext.define('Person', {
  name: 'unknown',
  constructor: function(name) {
    if(name) {
	  this.name = name;
	}
  },
  getName: function() {
    return this.name
  },
  eat: function(foodType) {
    return foodType;
  }
});

Ext.define('Student', {
  schoolName: '',
  constructor: function(schoolName) {
	if(schoolName) {
	  this.schoolName = schoolName || 'unknown';
	}
  },
  mixins: {
    eat: 'Person'
  },
  getSchoolName: function() {
	return this.schoolName;
  }
})

var stObj = Ext.create('Student', 'XYZ');
stObj.eat('sandwich');
```

##### Config
* declare public properties with default value, completely encapsulated form other class members
* Properties which are decalred via config, will have get(), set() method automatically if class doesn't have method already
* using config keyword
* must call init config method in constructor
```
Ext.define('Student', {
  config: {
    name: 'Ranjan',
	schoolName: 'Bharat Academy'
  },
  constructor: function(config) {
	this.initConfig(config); <--this create get and set method for all config properties
  }
});

var newStudent = Ext.create('Student', {name: 'ranjan', schoolName: 'Bharat Acdemy'});
newStudent.getName();
newStudent.setName('Jhon');

newStudent.getSchoolName();
newStudent.setSchoolName('DAV');

properties names: getName(), setName(name), getSchoolName(), setSchoolName(name)
```

* config property can not assign directly: newStudent.name = 'Gautam'; //invalid

##### Custom Setter - apply and update
* adding business logic to setter externally as get and set managed internally, for that there two method - apply and update
* apply() method for config property - apply logic before it assign value to config properties - apply<PropertyName> eg: applyName, applySchoolName
* update() method for config property - update logic after it assign value to config properties, two parameter - newVal, oldVal - update<PropertyName> eg: updateName, updateSchoolName
```
Ext.define('Student', {
  config: {
    name: 'unnamed',
	schoolName: 'unknown'
  },
  constructor: function(config) {
    this.initConfig(config);
  },
  applyName: function(name) {
    return Ext.String.capitalize(name);
  },
  updateName: function(newVal, oldVal) {
    console.log(newVal, oldVal);
  }
})

var newStudent = Ext.create('Student', {name: 'ranjan', schoolName: 'XYZ'});
newStudent.setName('Jhon');
```

##### Custom Event
* define custom event using  Ext.mixins.Observable mixin.
* common interface for publishing event - 5, 6
* Ex: fire event whenever name is updating
```
Ext.define('Student', {
  config: {
    name: 'Raja'
  },
  mixins: {
    observable: Ext.util.Observable
  },
  constructor: function(config) {
	this.mixins.observable.constructor.call(this, config);
  },
  updateName: function(newVal, oldValue) {
    this.fireEvent('studentnameChange', newValue);
  }
});

var newStudent = Ext.create('Student', {name: 'Ranjan'});

newStudent.on('studentnameChange', function(name) {
  alert("Student name "+ name+ " has been changed");
});
newStudent.setName('Pankaj');
```


### Working with DOM
* Ext js -> DHTML lib
* For cross browser issue Ext js includes following clasess - 
1. Ext.dom.Element - Main class in Extjs that wraps single HTML Dom Element, includes dom manipulation methods with normalizes cross browser issue
2. Ext.dom.CompositeElement - includes collection of DOM elements, includes methods to manipulate, filter, perform specific action on the collection of DOM Element.
3. Ext.dom.Helper - includes methods to create dom elements using specified attribute like tag, children, cls and html.
4. Ext.dom.Query - search for the dom element using css3 selector, its own selector and basic XPath query syntax.

##### Ext.dom.element
* Wraps the actual dom element.
* includes methods to modify dom element
* manages cross browser issues.
* Ext.get() and Ext.fly() methods return object of Ext.dom.Element class
* Ext.get() - returns object of Ext.dom.Element for the specified id of existing dom.
* Ext.fly() - same as Ext.get(), but it is designed to manipulate the dom and doesn't store reference in memory.

```
Fisrt Name: <input type="text" id="txtFirstName">
Last Name: <input type="text" id="txtLastName">

Ext.onReady(function() {
  var txtFirst = Ext.get('txtFirstName');
  txtFirst.set({"value": "ranjan"});
  Ext.fly('txtLastName').set({"value": "Kumar"});
  console.log(txtFirst.$classsName); //return name of the class - Ext.dom.Element
});
```

##### Composite element - Ext.dom.CompositeElement
* wraps multiple Ext.dom.Element instances
* Ext.select() - takes css selector as a string parameter and retuen an instance of Ext.dom.CompositeElement or Ext.dom.CompositeElementLite
* Syntax: Ext.select(selector, [unique], [root]);
```
First Name: <input type="text" id="txtFirstName">
First Name: <input type="text" id="txtFirstName">

Ext.onReady(function() {
  var inputElements = Ext.select('input');
  inputElements.set({'style': 'background-color:yellow'});
});
```

##### DOM Helper:
* add, modify, remove dom element 
* uses json based syntax with special attibutes to create new DOM Element:
1. Tag - 
2. children or cn
3. cls - class for that element
4. html - inner html
5. id - id of the element
```
Ext.onReady(function() {
	var dh = Ext.DomHelper;

	var listItem = {
		id: 'dhlist',
		tag: 'ul',
		children: [
			{
				tag: 'li',
				html: 'item 1'
			},
			{
				tag: 'li',
				html: 'item 2'
			},
			{
				tag: 'li',
				html: 'item 3'
			}
		]
	}
	dh.append('div1', listItem);
})
```

### Component
* Group of UI elements
* inherits from Ext.Component class which inherits from Ext.Base
* Eg: Viewport, panel, container, grid, textfield, combobox, numberfield etc.
```
Ext.onReady(function() {
  Ext.create('Ext.Component', {
    id: 'myComponent',
	renderTo: Ext.getBody(),
	html: 'Hello world'
  })
})
```

* All the component in Ext js are registered with Ext.ComponentManager class on creation,
so we can that using Ext.getCmp()
* above component can be accessed using Ext.getCmp('myComponent');

##### Component life cycle	
* Initializing - Registering with Ext.ComponentMamager
* Rendering - Creating Dom Component, adding to DOM Hierarchy with events, css, attributes etc.
* Destruction - Removing event, unregistering with Ext.ComponentManager

##### Extjs 6 component
1.  ComboBox 	-	Ext.form.field.ComboBox			- 		combobox / combo
2.  RadioButton  -	Ext.form.field.Radio			-		radio / radiofield
3.  Checkbox		-	Ext.form.field.Checkbox		-		checkbox / checkboxfield
4.  TextField	-	Ext.form.field.TextField		-		textfield
5.  Label		-	Ext.form.Label					-		label
6.  Button		-	Ext.button.Button				-		button
7.  DateField	-	Ext.form.field.Date				-		datefield
8.  File Upload	-	Ext.form.field.File				-		filefield / fileuploadfield
9.  Hidden Field	-	Ext.form.field.Hidden		-		hidden
10. Number Field	-	Ext.form.field.Number		-		numberfield
11. Spinner		-	Ext.form.field.Spinner			-		spinnerfield
12. Text Area	-	Ext.form.field.TextArea			-		teatarea
13. Time Field	-	Ext.form.field.Time				-		timefield
14. Trigger		-	Ext.form.field.Trigger			-		triggerfield, trigger
15. Chart		-	Ext.chart.CartesianChart		-		chart
16. Html editor	-	Ext.form.field.HtmlEditor		-		htmleditor

* xtype - symbolic name for component eg: Ext.panel.Panel -> xtype - panel


### Container
* Component holder
* add, remove, insert component
* Ext.container.Container base class for all container
* add component - using config property or add() method
```
Ext.onReady(function() {
  var comp1 = Ext.create(Ext.Component, {
    html: 'Component 1'
  })
  
  var comp2 = Ext.create(Ext.Component, {
    html: 'Component 2'
  })
  
  var comp3 = Ext.create(Ext.Component, {
    html: 'Component 3'
  })
  
  var comp4 = Ext.create(Ext.Component, {
    html: 'Component 4'
  })
  
  var container1 = Ext.create('Ext.container.Container', {
    style:{borderColor: 'red', borderStyle: 'solid', borderWidth: '1px'},
	width: '50%',
	padding: '5 5 5 5',
	items: [comp3, comp4]
  });
  
  var container2 = Ext.create('Ext.container.Container', {
	renderTo: Ext.getBody(),
	title: 'Container',
	border: 1,
    style:{borderColor: '#000000', borderStyle: 'solid', borderWidth: '1px'},
	width: '50%',
	padding: '5 5 5 5',
	items: [comp1, comp2]
  })
  
  container2.add(container1);
})
```

##### List of important container:
1. Ext.container.Viewport  -	viewport	- viewable application area, application main area - north, west, south, east, center
2. Container	- container - lightwight container, functionality like add, insert, remove item
3. Ext.panel.Panel - panel - container with header, tool, body, toolbar, components, 
4. Ext.form.Panel - form - standard container for form, 
5. Ext.form.FieldContainer - fieldcontainer - labelable mixins so that it can be rendered as with label and error message
6. Ext.form.FieldSet - fieldset - group of field in Ext.form.Panel
7. Ext.grid.Panel - grid - large amount of tabular data and other filtering 
8. Ext.container.ButtonGroup - buttongroup - organize button in tabular manner
9. Ext.tab.Panel - tabpanel - basic tab container
10. Ext.tree.Panel - treepanel - tree structure UI
11. Ext.menu.Menu - menu - Menu container
12. Ext.toolbar.Toolbar - toolbar - container for toolbar item button, text, fill etc

### LAyout
* within container, with layout property 
* Inherit from Ext.layout.container.Container
* layout: 'auto' or layout: {type: 'auto'}
* list of Extjs layout
1. Absolute
2. Accordion
3. Anchor
4. Auto
5. Border
6. Card
7. Fit
8. Form
9. HBox
10. Table
11. VBox

```
Ext.onReady(function() {
  var comp1 = Ext.create('Ext.Component', {
    html: 'Component 1',
	padding: '5 5 5 5'
  })
  
  var comp2 = Ext.create('Ext.Component', {
    html: 'Component 2',
	padding: '5 5 5 5'
  })
  
  var comp3 = Ext.create('Ext.Component', {
    html: 'Component 3',
	padding: '5 5 5 5'
  })
  
  var comp4 = Ext.create('Ext.Component', {
    html: 'Component 4',
	padding: '5 5 5 5'
  })
  
  var container1 = Ext.create('Ext.container.Container', {
    layout: {
		type: 'vbox'
	},
	padding: '5 5 5 5',
	items: [comp3, comp4]
  })
  
  Ext.create('Ext.container.Container', {
	style: {borderStyle: 'solid', borderColor: 'red', borderWidth: '1px'},
	renderTo: Ext.getBody(),
	padding: '5 5 5 5',
	layout: 'hbox',
	items: [comp1, comp2, container1]
  })
});

```

### Comoponents Query
* Extjs provides a singleton class Ext.ComponentQuery to search for components in the html page with a syntax similar to  css selector
* provides different methods for performing different task - adding property in component class, creating an object of an component, get config property of an component, query to search an component etc
* Query type
1. xtype: by xtype
2. itemid or id: must be prefixed with #
3. Attributes: by attibutes or config properties
4. descendent: by descendent
5. Direct Child: 
6. Parent: Ext.ComponentQuery.query('textfield ^ panel'); all panel which is parent of textfield
```
Ext.onReady(function () {

    Ext.create('Ext.container.Container', {
        id:'myContainer',
        renderTo: Ext.getBody(),
        padding: '5 5 5 5',
        layout: { type: 'vbox' },
        items: [
            {
                xtype: 'textfield',
                fieldLabel:'First Name'
            },
            {
                xtype: 'textfield',
                fieldLabel: 'Last Name'
            },
            {
                xtype: 'panel',
                layout:'vbox',
                items: [
                    {
                        xtype: 'datefield',
                        fieldLabel: 'Date of Birth'
                    },
                    {
                        xtype: 'container',
                        items: [
                            {
                                xtype: 'textfield',
                                fieldLabel: 'email',
                                itemId:'email'
                            }
                        ]
                    }
                ]
            }
                    
        ]

    });
            
    var dateFields = Ext.ComponentQuery.query('container datefield');
    console.log('DateField in Containers: ');
    console.log(dateFields);

    var dateFieldsInPanels = Ext.ComponentQuery.query('panel > datefield');
    console.log('Child DateField in Panel: ' );
    console.log(dateFieldsInPanels);

    var emailInMyContainer = Ext.ComponentQuery.query('#myContainer > #email');
    console.log('#email inside #myContainer');
    console.log(emailInMyContainer);
});
```

### Viewport
* for SPA
* render it self in document body

* mainView config - intial view to render, here view class is School.view.Viewport
* now create School.view.Viewport class
```
Ext.application({
	name: 'School',
	mainView: 'School.view.Viewport'
});

Ext.define('School.view.Viewport', {

	extend: 'Ext.container.Viewport',
	alias: 'widget.StudentViewport',
	requires: ['Ext.menu.Menu','School.view.ViewportController'],
	controller:'viewport',
	config: {},
	constructor: function(config) {        
		return this.callParent(arguments);
	},

	initComponent: function() {
		Ext.apply(this, {
			id: 'StudentViewportID',
			title: 'Student Information',
			
			layout: {
				type: 'border'
			},
			items: [{
				region: 'north',
				border: true,
				margins: '0 0 5 0',
				items: [{
					xtype: 'container',
					html: '<h1 class="x-panel-header">Extjs website</h1>'
				}, {
					xtype: 'toolbar',
					itemId: 'schoolToolbar',
					enableOverflow: true,
					items: [{
						xtype: 'button',
						// default for Toolbars
						text: 'Add Tab',
						itemId: 'btnAddtabs',
						listeners: {
							click: 'onAddTab'
						}
					}, {
						xtype: 'button',
						// default for Toolbars
						text: 'Add Window',
						itemId: 'btnAddwindow',
						listeners: {
							click: 'onAddWindow'
						}
						
					}, {
						xtype: 'splitbutton',
						text: 'Split Button'
					},
					
					'->',
					{
						xtype: 'textfield',
						name: 'field1',
						emptyText: 'enter search term'
					},
					'-',
					'text 1',                    
					{
						xtype: 'tbspacer'
					},                    
					'text 2', {
						xtype: 'tbspacer',
						width: 50
					},                    
					'text 3']
				}]
			}, {
				region: 'west',                
				collapsible: true,
				title: 'Navigation',
				width: 250,
				split: true,
				items: [{
					xtype: 'menu',
					width: '100%',
					plain: true,
					floating: false,
					showSeparator: true,

					items: [{
						text: 'Menu item 1'

					}, {
						xtype: 'menuseparator'
					}, {
						text: 'Menu item 2'
					}, {
						xtype: 'menuseparator'
					}, {
						text: 'Menu item 3'
					}]
				}]

			}, {
				region: 'south',
				title: 'South Panel',
				collapsible: true,
				html: 'Information goes here',
				split: true,
				height: 100,
				minHeight: 100
			}, {
				region: 'east',
				title: 'East Panel',
				split: true,
				width: 150
			}, {
				region: 'center',
				xtype: 'tabpanel',
				activeTab: 1,
				items: [{
					title: 'Default Tab',
					html: 'The first tab\'s content. Others may be added dynamically'
				}, {
					title: 'Second Tab',
					html: 'The second tab\'s content. Others may be added dynamically'
				}]
			}]
		});

		this.callParent(arguments);
	}

});

Ext.define('School.view.ViewportController', {
	extend: 'Ext.app.ViewController',

	alias: 'controller.viewport',

	onAddWindow: function(sender, record) {
		Ext.Msg.alert('Add Window', 'Add a new window here.');
	},

	onAddTab: function(choice) {
		Ext.Msg.alert('Add Tab', 'Add a new tab here.');
	}
});
``` 

### MessageBox
* Singleton instace of Ext.window.MessageBox
* 4 types of boxes - alert, confirm, prompt, custom

#### Alert Box
```
Ext.Msg.alert('Status', 'This is Ext JS message box.');
or
var msg = Ext.create('Ext.window.MessageBox');
msg.alert('Status', 'This is Ext JS message box.');
```
* if multiple statement fired at the same time, the latest alert will be shown as it Msg is singleton

#### Confirm Box
* dialog with two button - yes, no
```
Ext.Msg.confirm("Confirmation", "Do you want to Save changes?", function(btnText){
	if(btnText === "no"){
		Ext.Msg.alert("Alert", "You have confirmed 'No'.");
	}
	else if(btnText === "yes"){
		Ext.Msg.alert("Alert", "You have confirmed 'Yes'.");
	}
}, this);
```

#### Propmpt box
```
Ext.Msg.prompt("Ext JS Tutorials", "Please enter your Sencha Id:", function(btnText, sInput){
	if(btnText === 'ok'){
		Ext.Msg.alert("Status", "You entered:" + sInput);
	}
}, this);
```

#### Custom box
```
Ext.Msg.show({
	title : 'Save',
	msg : 'Do you want to Save the changes? ',
	width : 300,
	closable : false,
	buttons : Ext.Msg.YESNOCANCEL,
	buttonText : 
	{
		yes : 'Yes & Continue',
		no : 'No & Continue',
		cancel : 'Discard'
	},
	multiline : false,
	fn : function(buttonValue, inputText, showConfig){
		Ext.Msg.alert('Status', buttonValue);
	},
	icon : Ext.Msg.QUESTION
});
```

### Progressbar
* Extjs 4
* two modes - manual and automatic
* 

## Advanced 
### Model
####Extjs Data Package
* Ext.data includes classes that deals with saving and retrieving data from the server
* Important classes: 
1. Model - Ext.data.Model
2. Store - Ext.data.Store
3. Proxy - Ext.data.proxy.Proxy
4. Session - Ext.data.Session

| Extjs Form view | Model | Proxy | Server |

| Extjs GridView | Store | Proxy | Server |
                    |
				  Model

* Model class include proxy which fetch the single record from the server to display in to Extjs Form view
* Store includes model and proxy to get collection of record from remote server to display them into GridView
* Proxy can be associated with Model class or Store class

#### Model
* Ext.data.Model - defines shape of data
* Model definition includes fields, validations and methods. It is M part of MVC / MVVM
* Created Model Folder
* Must be derived from Ext.data.Model class
```
Ext.define('Student', {
  extend: 'Ext.data.Model',
  idProperty: 'Id',
  fields: [
	{name: 'Id', type: 'int'},
	'firstName',
	'lastName'
  ]
})
```

* defines 3 fields - Id, firstName, lastName using fields config
* if you do not specify type- by default it would be string
* Extjs support different types - auto, int, string, float, Boolean and date
```
Ext.define('Student', {
  extend: 'Ext.data.Model',
  idProperty: 'Id',
  fields: [
	{name: 'Id', type: 'int'},
	'firstName',
	'lastName'
  ],
  validators: {
	firstName: 'presence',
	lastName: {type: 'length', min: 2}
  }
})
```
* validator config defines validation for field.
* isValid() method determines weather a record satisfies all the validator  or not
```
var studentRecord = Ext.create('Student',{
    firstName:'',
    lastName: 'J'
});

if (!studentRecord.isValid())
{
    var validation = studentRecord.getValidation();
    console.log('First Name: ' + validation.get('firstName'));
    console.log('Last Name: ' + validation.get('lastName'));
}
```

* Out of the box validators:
1. Email
2. Exclusion
3. Format
4. Inclusion
5. Length
6. presence
7. Range

### Custom Field Type
* default field type - auto, int, string, float, Boolean and date.
* we can also define custom field type with validation which can be used in multiple model
```
Ext.define('Gender', {
  extend: 'Ext.data.field.String',
  alias: 'data.field.gender',
  validators: {
	type: 'inclusion',
	list: ['female', 'male']
  }
})

Ext.define('Student', {
  extend: 'Ext.data.Model',
  idProperty: 'Id',
  fields: [
	{name: 'Id', type: 'int'},
	'firstName',
	'lastName',
	{name: 'gender', type: 'gender'}
  ]
})

var studentRecord = Ext.create('Student', {
  firstName: 'Jhon',
  lastName: 'Bond',
  gender: 'Test'
})

if(!studentRecord.isValid()) {
  var validation = studentRecord.getValidation();
  console.log('Gender : ' + validation.get('gender'));
}
```


### Association Between model
* One to one, One to many, many to many



container -> Ext.Container -> xtype -> 
component -> Ext.Component -> 
when no xtype -> Extjs used by default xtype -> Panel

Extjs - 4.x -desktop only, 5.x - mobile (same core), 6.x - sencha touch

Toolkits -> Views (Component)
			 ^ 
		|--Utilities
		|	 ^ 
		|	MVC/VM
		|	 ^ 
	  Core 	Data
		|	 ^ 
		|	DOM
		|	 ^
		|--	Class/Loader 

Package Structure
Ext
 |
 |-- Classic-- theme=*
 | 
 |-- core
 |
 |-- modern
 |
 |-- charts
 |
 |-- ux

 

## Viewport -> not required renderTo
* Specialized container
* Ext.container.Viewport
* Viewable area in browser
* can be only one viewport in SPA
* render itself in document.body, automatically resize itself to the size of the browser
