<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Functions/Variables/parameters](#functionsvariablesparameters)
    - [All functions outside objects/classes should use function declaration instead of function expression](#all-functions-outside-objectsclasses-should-use-function-declaration-instead-of-function-expression)
	- [All variables should be declared on the top of the function with only one "var"](#all-variables-should-be-declared-on-the-top-of-the-function-with-only-one-var)
    - [An exception to the previous rule are control variables used in loops should be declared inside the loop.](#an-exception-to-the-previous-rule-are-control-variables-used-in-loops-should-be-declared-inside-the-loop-note-variables-used-inside-loop-body-should-also-be-declared-on-top-of-the-function-according-to-the-previous-rule)
    - [In the class method the "this" should be always replaced with "that" .](#in-the-class-method-the-this-should-be-always-replaced-with-that-)
    - [Variable declaration should be done in following order:](#variable-declaration-should-be-done-in-following-order)
    - [Public method/function parameters should be wrapped in an object names "args" if more than 2](#public-methodfunction-parameters-should-be-wrapped-in-an-object-names-args-if-more-than-2)
    - [Use .bind to set context of function](#use-bind-to-set-context-of-function)
    - [Add comments to boolean parameters](#use-comments-for-boolean-parameters)
- [Classes/Modules](#classesmodules)
    - [All module related constants should be wrapped in a single object "_consts"](#all-module-related-constants-should-be-wrapped-in-a-single-object-_consts)
    - [Private class members should be prefixed with "_"](#private-class-members-should-be-prefixed-with-_)
    - [The order of class members definitions should as follow:](#the-order-of-class-members-definitions-should-as-follow)
    - [All the class properties should be initialized with default value in class definition.](#all-the-class-properties-should-be-initialized-with-default-value-in-class-definition)
    - [All the reference type class properties should be defaulted with "null" in class definition and properly initialized in class constructor (otherwise all class instances with share the same reference)](#all-the-reference-type-class-properties-should-be-defaulted-with-null-in-class-definition-and-properly-initialized-in-class-constructor-otherwise-all-class-instances-with-share-the-same-reference)
    - [Each class should call its parent "init" during initialization](#each-class-should-call-its-parent-init-during-initialization)
- [Naming](#naming)
    - [Classes and modules, that require using of "new", should be named with PascalCase (capital first letter)](#classes-and-modules-that-require-using-of-new-should-be-named-with-pascalcase-capital-first-letter)
    - [Variables and methods should be named with camelCase](#variables-and-methods-should-be-named-with-camelcase)
    - [Constants (global and class ones) should be named with camelCase and grouped in namespace consts or _consts (local)](#constants-global-and-class-ones-should-be-named-with-camelcase-and-grouped-in-namespace-consts-or-_consts-local)
    - [Variables storing jQuery object references should be prefixed with "$"](#variables-storing-jquery-object-references-should-be-prefixed-with-)
    - [View model events, bound to view element should be prefixed with "on"](#view-model-events-bound-to-view-element-should-be-prefixed-with-on)
    - [Event names should be in present tense](#event-names-should-be-in-present-tense)
- [Formatting](#formatting)
    - [Between logically separated code block there should be one and only one black line](#between-logically-separated-code-block-there-should-be-one-and-only-one-black-line)
    - [One blank line should be placed right after variable declaration](#one-blank-line-should-be-placed-right-after-variable-declaration)
    - [There should be a blanc line between each property group (constants, private properties, public properties) in class definition](#there-should-be-a-blanc-line-between-each-property-group-constants-private-properties-public-properties-in-class-definition)
    - [In if-else blocks the "else" should be on the same line with the closing brace](#in-if-else-blocks-the-else-should-be-on-the-same-line-with-the-closing-brace)
    - [In case the "if" has several rules and they are too long then separate them to new lines each, keeping the logical operator on the previous line. In this case one empty line should be added in the "if" block](#user-content-in-case-the-if-has-several-rules-and-they-are-too-long-then-separate-them-to-new-lines-each-keeping-the-logical-operator-on-the-previous-line-in-this-case-one-empty-line-should-be-added-in-the-if-block)
    - [When declare several objects the opening braces should be places on the same line with the closing one for the previous object](#when-declare-several-objects-the-opening-braces-should-be-places-on-the-same-line-with-the-closing-one-for-the-previous-object)
    - [Opening braces in code blocks should be places on the same line](#opening-braces-in-code-blocks-should-be-places-on-the-same-line)
    - [Code block should always have braces](#code-block-should-always-have-braces)
    - [Strings should be wrapped in double quotes](#strings-should-be-wrapped-in-double-quotes)
    - [An exception to the previous: when have "nested strings" should be wrapped in single quotes and the nested ones - with double quotes](#an-exception-to-the-previous-when-have-nested-strings-should-be-wrapped-in-single-quotes-and-the-nested-ones---with-double-quotes)
- [Promises](#promises)
	- [Each promise should be caught somewhere in the chain. If left uncaught an error will be thrown](#user-content-each-promise-should-be-caught-somewhere-in-the-chain-if-left-uncaught-an-error-will-be-thrown)
	- [Before using lastly the promise should be caught (even empty if not needed)](#user-content-before-using-lastly-the-promise-should-be-caught-even-empty-if-not-needed)
	- [If the promise should be resolved/rejected with several parameters they must be wrapped in an array or object)](#user-content-if-the-promise-should-be-resolvedrejected-with-several-parameters-they-must-be-wrapped-in-an-array-or-an-object)
- [Errors](#errors)
    - [Standardize server errors to JS compatible:](#standardize-server-errors-to-js-compatible)
- [Cyclomatic complexity](#cyclomatic-complexity)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

_Note:_ It is strongly recommend jsLint your code! (Useful VS extension [here](http://jslint4vs2010.codeplex.com/) import this [options file](https://gist.github.com/jordanilchev/6413332#file-jshintoptions-xml) )

### Functions/Variables/parameters

###### All functions outside objects/classes should use function declaration instead of function expression

_Good example:_
``` javascript
	function function1() {
	  ...
	}
```
_Bad example:_
``` javascript
	var function1 = function () {
	  ...
	};	
```

###### All variables should be declared on the top of the function with only one “var”

_Good example:_
``` javascript
	var variable1,
		variable2,
		variable3;
```
_Bad example:_
``` javascript
	var variable1;
	var	variable2;
	var variable3;
```				
###### An exception to the previous rule are control variables used in loops should be declared inside the loop. _NOTE: Variables used inside loop body should also be declared on top of the function, according to the previous rule._
	
_Good example:_
``` javascript
	for (var i = 0; i < length; i++) { }
	for (var j in obj) { } // this syntax should be avoided
```			
_Bad example:_
``` javascript
	var i,
		j;
		
	for (i = 0; i < length; i++) { }
	for (j in obj) { }	// this syntax should be avoided
```		
###### Always use forEach instead of for() when possible.
_Good example:_
``` javascript
	_.forEach(myArray, function(item) {
        }) // if using lodash/underscore

       myArray.forEach(function(item) {
       });
```			
_Bad example:_
``` javascript
	for (i = 0; i < length; i++) {  }
	for (j in obj) { }
```	

###### Always assign length property of an array to a variable when possible.
_Good example:_
``` javascript
	for(var i = 0, len = myArray.length; i < l; i++) { }
```			
_Bad example:_
``` javascript
	for (i = 0; i < myArray.length; i++) {  }
```	
	
###### In the class method the "this" should be always replaced with "that" when it is used more than once in the current method.
	
_Good example:_	
``` javascript	
	var UserDefinedClass = kendo.Class.extend({
		method1: function () {
			var that = this;
				
			that.method2();
                        that.method4();
		},
			
		method2: function () {
			var that = this;
				
			that.method2();
			that.method3();				
		}
	}
```			
_Bad example:_
``` javascript		
	var UserDefinedClass = kendo.Class.extend({
		method1: function () {
			this.method2();
		},
					
		method2: function () {
			this.method2();
			this.method3();				
		}
	}
```		
###### In the class method the "this" should not be replaced with "that" when it is used only once in the current method.

_Good example:_	
``` javascript	
	var UserDefinedClass = kendo.Class.extend({
		method1: function (name) {
			
		        return this.items[name];
		}
	}
```			
_Bad example:_
``` javascript		
	var UserDefinedClass = kendo.Class.extend({
		method1: function (name) {
                        var that = this;

			that.items[name];
		}
	}
```		

###### Variable declaration should be done in following order:

    * replacement of "this"
    * unassigned variables
    * assigned variables
		
_Good example:_
``` javascript		
	var that = this,
		unasignedVar1,
		unasignedVar2,
		assignedVar1 = 1,
		assignedVar1 = "some string";
```	
_Bad example:_
``` javascript
	var assignedVar1 = 1,
		unasignedVar1,
		that = this,
		unasignedVar2,
		assignedVar1 = "some string";
```		
###### Public method/function parameters should be wrapped in an object names "args" if more than 2
		
_Good example:_
``` javascript		
	var UserDefinedClass = kendo.Class.extend({		
		publicMethod1: function (parameter) {
			...
		},
		
		publicMethod1: function (args) {
			var parameterValue1 = args.parameterKey1,
				parameterValue2 = args.parameterKey2,
				parameterValue3 = args.parameterKey3;
			...
		},
	})
```	
_Bad example:_
``` javascript		
	var UserDefinedClass = kendo.Class.extend({		
		publicMethod1: function (parameter) {
			...
		},
		
		publicMethod1: function (parameter1, parameter2, parameter3) {			
			...
		},
	})		
```		

###### Use .bind to set context of function
		
_Good example:_
``` javascript		
  myService.bind(myService.events.myEvent, that.myCallback.bind(that));
```	
_Bad example:_
``` javascript
  myService.bind(myService.events.myEvent, $.proxy(that.myCallback, that));		
```	

###### Use comments for boolean parameters		
_Good example:_
``` javascript		
  myService.executeFunction(/* isAsync */ true, /* isUpload */ false, /* isNew */ true);
```	
_Bad example:_
``` javascript
  myService.executeFunction(true, false, true, true, false, null, false);		
```	
### Classes/Modules
		
###### All module related constants should be wrapped in a single object "_consts"
	
_Good example:_
``` javascript
	var _consts = {};
	...
	_consts = { 
		const1: "constValue1",
		const2: "constValue2"
		}
```	
_Bad example:_
``` javascript
	var const1 = "constValue1",
		const2 = "costValue2";
```		
		
###### Class consts should be wrapped in a single object "consts"
	
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		consts: {
			const1: value1,
			const2: value2
		}
	})	
```	
_Bad example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		const1: value1,
		const2: value2
	})	
```	

###### Events should be wrapped in a single object "events"
	
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Observable.extend({
		events: {
			event1: "eventValue1",
			event2: "eventValue2"
		}
	})	
```	
_Bad example:_
``` javascript
	var UserDefinedClass = kendo.Observable.extend({
		event1: "eventValue1",
		event2: "eventValue2"
	})	
```	

###### Private class members should be prefixed with "_"
	
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		publicField: publicFieldValue,
		
		_privateField: privateFieldValue,

		publicMethod: function () { },
		
		_privateMethod: function () { }
	})	
```	
_Bad example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		publicField: publicFieldValue,
		privateField: privateFieldValue,

		publicMethod: function () { },
		privateMethod: function () { }
	})	
```	
###### The order of class members definitions should as follow:
   - constants
   - public properties
   - private properties
   - class constructor (init)
   - public methods
   - private methods
	
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		consts: {
			classConst1: "const value",
			classConst2 : "const value"
		},
				
		publicField1: publicFieldValue,
		publicField2: publicFieldValue,
		
		_privateField1: privateFieldValue,
		_privateField2: privateFieldValue,

		init: function () { },
		
		publicMethod: function () { },
		
		_privateMethod: function () { }
	})	
```	
_Bad example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		classConst1 : "const value",
		classConst2 : "const value"
		privateField: privateFieldValue,
		publicField: publicFieldValue,
		publicMethod: function () { },
		privateMethod: function () { }
		init: function () { }
	})	
```	
###### All the class properties should be initialized with default value in class definition.
		
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		publicField1: publicFieldDefaultValue,
		publicField2: publicFieldDefaultValue,
		
		_privateField1: privateFieldDefaultValue,
		_privateField2: privateFieldDefaultValue
	})	
```	
_Bad example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		publicField1,
		publicField2,
		
		_privateField1,
		_privateField2
	})	
```	
###### All the reference type class properties should be defaulted with "null" in class definition and properly initialized in class constructor (otherwise all class instances with share the same reference) 
		
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		arrayProperty: null,
		objectProperty: null,
		
		init: function () { 
			var that = this;
			
			that.arrayProperty = [];
			that.objectProperty = {};
		}
	})	
```	
_Bad example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		arrayProperty: [],
		objectProperty: {},
		
		init: function () { }
	})		
```	
###### Each class should call its parent "init" during initialization
	
_Good example:_
``` javascript
	var BaseClass,
		DerivedClass;

	BaseClass = kendo.Class.extend({
		init: function () {
			var that = this;

			kendo.Class.fn.init.apply(that, arguments);
		}
	})

	DerivedClass = BaseClass.extend({
		init: function () {
			var that = this;

			BaseClass.fn.init.apply(that, arguments);
		}
	})
```	
_Bad example:_
``` javascript
	var BaseClass,
		DerivedClass;

	BaseClass = kendo.Class.extend({
		init: function () { }
	})

	DerivedClass = BaseClass.extend({
		init: function () { }
	})
```
### Naming
		
###### Classes and modules, that require using of "new", should be named with PascalCase (capital first letter) 
		
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		...
	});

	function UserDefinedModule() {
		...
	}
```
_Bad example:_
``` javascript

	var userDefinedClass = kendo.Class.extend({
		...
	});

	function userDefinedModule() {
		...
	}
```		
###### Variables and methods should be named with camelCase 
		
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		methodDeclaration: function () {
			var variableDeclaration;					
		}
	}
```
_Bad example:_
``` javascript

	var UserDefinedClass = kendo.Class.extend({
		MethodDeclaration: function () {
			var VariableDeclaration;					
		}
	}				
```	
###### Constants (global and class ones) should be named with camelCase and grouped in namespace consts or _consts (local)

_Good example:_
``` javascript	
	var _consts,
		otherVar;

	_consts: {
		const1: "const value",
		const2 : "const value"
	};

```
_Bad example:_
``` javascript

	var _consts = {};
	
	_consts.CostKey1 = constsValue1;
	_consts.CONST_KEY = constsValue1;
```		
###### Variables storing jQuery object references should be prefixed with "$"
		
_Good example:_
``` javascript
	var $placeholder = $("#placeholder");
```
_Bad example:_
``` javascript

	var placeholder = $("#placeholder");	
```					
###### View model events, bound to view element should be prefixed with "on"
	
_Good example:_
``` javascript
	var viewModel = new kendo.data.ObservableObject({
		init: function () {
			...
		},

		onButtonClick: function () {
			...
		}
	});
```
_Bad example:_
``` javascript

	var viewModel = new kendo.data.ObservableObject({
		init: function () {
			...
		},

		buttonClick: function () {
			...
		}
	})		
```		

###### Event names should be in present tense
	
_Good example:_
``` javascript
	var viewModel = new kendo.data.ObservableObject({
		events: {
			change: "change",
			select: "select"
		}
	});
```
_Bad example:_
``` javascript

	var viewModel = new kendo.data.ObservableObject({
		events: {
			changed: "changed",
			selected: "selected"
		}
	})		
```		
			
### Formatting

###### Between logically separated code block there should be one and only one black line
	
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		method: function () {
			Goup1Operation1;
			Goup1Operation2;
			Goup1Operation3;
			   
			Goup2Operation1;
			Goup2Operation2;
		}
	}
```
_Bad example:_
``` javascript

	var UserDefinedClass = kendo.Class.extend({
		method: function () {
			Goup1Operation1;
			Goup1Operation2;
			Goup1Operation3;
			   
							   
			Goup2Operation1;
			Goup2Operation2;
		}
	}
```				
###### One blank line should be placed right after variable declaration 
	
_Good example:_
``` javascript
	var variable1,
		variable2,
		variable3;

	operation1;
	operation2;
```
_Bad example:_
``` javascript

	var variable1,
		variable2,
		variable3;
	operation1;
	operation2;
```
###### One blank line should be placed between function members 
	
_Good example:_
``` javascript
	var a = {
            firstFunc: function() {
            },

            secondFunc: function() {
            }
        }
```
_Bad example:_
``` javascript
	var a = {
            firstFunc: function() {
            },
            secondFunc: function() {
            }
        }
```
###### There should be a blank line between each property group (constants, private properties, public properties) in class definition
		
_Good example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		consts: {
			classConst1: "const value",
			classConst2 : "const value"
		},
				
		publicField1: publicFieldValue,
		publicField2: publicFieldValue,
		
		_privateField1: privateFieldValue,
		_privateField2: privateFieldValue,

		init: function () { },
		
		publicMethod: function () { },
		
		_privateMethod: function () { }
	})	
```
_Bad example:_
``` javascript
	var UserDefinedClass = kendo.Class.extend({
		consts: {
			classConst1: "const value",
			classConst2 : "const value"
		},			
		publicField1: publicFieldValue,
		publicField2: publicFieldValue,
		_privateField1: privateFieldValue,
		_privateField2: privateFieldValue,
		init: function () { },
		publicMethod: function () { },
		_privateMethod: function () { }
	})
```			
###### In if-else blocks the "else" should be on the same line with the closing brace
	
_Good example:_
``` javascript		
	if (condition) {
		...
	} else {
		...
	}
```
_Bad example:_
``` javascript
		
	if (condition) {
		...
	} 
	else {
		...
	}			
```		

###### In case the "if" has several rules and they are too long then separate them to new lines each, keeping the logical operator on the previous line. In this case one empty line should be added in the "if" block
	
_Good example:_
``` javascript		
	if (condition1 || 
		condition2 || 
		condition3 || 
		condition4) {
		
		operation1; 
	} else {
		operation2;
	}
```
_Bad example:_
``` javascript
	if (condition1 || 
		condition2 || 
		condition3 || 
		condition4) {		
		operation1; 
	} else {
		operation2;
	}		
```	

``` javascript
	if (condition1 
		|| condition2 
		|| condition3 
		|| condition4) {
		
		operation1; 
	} else {
		operation2;
	}		
```	

###### When declare several objects the opening braces should be places on the same line with the closing one for the previous object
	
_Good example:_
``` javascript
	var objectsArray = [{
			member1: value1,
			member2: value2
		}, {
			member1: value1,
			member2: value2
		}, {
			member1: value1,
			member2: value2
		}];
```
_Bad example:_
``` javascript

	var objectsArray = [
		{
			member1: value1,
			member2: value2
		},
		{
			member1: value1,
			member2: value2
		},
		{
			member1: value1,
			member2: value2
		}
	]			
```		
###### Opening braces in code blocks should be places on the same line
	
_Good example:_
``` javascript
	if (condition) {
	}
```
_Bad example:_
``` javascript

	if (condition) 
	{
	}
```					
###### Code block should always have braces
		
_Good example:_
``` javascript
	if (condition) {
		operation
	}
```
_Bad example:_
``` javascript

	if (condition)
		operation	
```	
###### Strings should be wrapped in double quotes 
		
_Good example:_
``` javascript
	var variable = "string value";
```
_Bad example:_
``` javascript

	var variable = 'string value';		
```	
	
###### An exception to the previous: when have "nested strings" should be wrapped in single quotes and the nested ones - with double quotes

_Good example:_
``` javascript
	var htmlTemplate = '<span id="span-id"></span>';
```
_Bad example:_
``` javascript

	var htmlTemplate = "<span id='span-id'></span>";
```

### Promises

###### Each promise should be caught somewhere in the chain. If left uncaught an error will be thrown 

_Good example:_
``` javascript
	function function1() {
	  return promiseReturningFunction()
	    .then(function () { ... })
	    .catch(function () { ... });
	}
```
_Bad example:_
``` javascript
	function function1() {
	  return promiseReturningFunction()
	    .then(function () { ... });
	}	
```

###### Before using `lastly` the promise should be caught (even empty if not needed)

_Good example:_
``` javascript
	function function1() {
	  return promiseReturningFunction()
	    .then(function () { ... })
	    .catch(function () { ... })
	    .lastly(function () { ... });
	}
```
_Bad example:_
``` javascript
	function function1() {
	  return promiseReturningFunction()
	    .then(function () { ... })
	    .lastly(function () { ... });
	}	
```

###### If the promise should be resolved/rejected with several parameters they must be wrapped in an array or an object

_Good example:_
``` javascript
	function function1() {
	  return new Promise(function(resolve, reject){
	  	resolve({
	  		param1: param1, 
	  		param2: param2
  		});
	  });
	}

	function function2() {
	  function1()
	    .then(function (params) {
	    	//params.param1 and params.param2 are available
	    });
	}
```
_Bad example:_
``` javascript
	function function1() {
	  return new Promise(function(resolve, reject){
	  	resolve(param1, param2);
	  });
	}

	function function2() {
	  function1()
	    .then(function (param1, param2) { 
	    	//in here only param1 will be received
	    });
	}
```

### Errors

###### Standardize server errors to JS compatible:

```javascript
function ErrorPaymentRequired(e) {
    var err = Error.call(this, e.Message);

    err.name = "ErrorPaymentRequired";
    err.innerError = e;
    return err;
}
```

### Cyclomatic complexity

[definition](http://en.wikipedia.org/wiki/Cyclomatic_complexity)

We try to keep our code less complex as possible, so please keep your cyclomatic complexity below 10 for single method.

In short: The cyclomatic complexity is calculated by adding 1 to the following:

* Number of branches (such as if, while, and do).
* Number of case statements in a switch.
* Loops sometime increase cyclomatic complexity so take this into account as well.