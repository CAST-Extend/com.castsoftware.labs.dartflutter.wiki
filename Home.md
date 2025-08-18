Welcome to the com.castsoftware.labs.dartflutter wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [Use cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [List of links with other objects](#linksother)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for the DART Language.

<a name="situation"></a>
# In what situation should you install this extension?
If your application contains DART source code and you want to view these object types and their links with other objects, then you should install this extension.

<a name="usecases"></a>
# Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Knowledge Discovery with CAST Imaging is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3, and will be also in future versions.
It relies on UA and Extension SDK.   
Furthermore, it has been tested with:    
- CAST AIP 8.3.49  

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.


<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions

The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:
The source code for Dart  need to be delivered with the following file extensions:

|Source Code Type                   | Required Extension |  Mandatory/Optional | Comments   |
| --------------------------------- | ----------------- |  ------------------ | -------------   |
| DART Source files           | *.dart   | Mandatory   | N/A   |



<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio using a User Defined UA Job by Selecting DART from the technology list.



Add the following lines in the code-scanner-config.xml file and restart console services.

        <discoverer extensionId="com.castsoftware.labs.dartflutter" dmtId="dartfilediscoverer"

                    fileExtensions=".DART;.dart" label="Dart Files"/>

<a name="checks"></a>

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
# What results can you expect?

The following objects will be displayed in CAST Enlighten.

|icon|Object ID   |Object Type   | Description |  
| ---| ----------------|:----------------|:----------------|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dartflutter/main/DARTFLUTTERAbstractClass.ico" alt="Abstract Class" width="32" height="32"> |DARTFLUTTERAbstractClass|DARTFLUTTER Abstract Class|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dartflutter/main/DARTFLUTTERClass.ico" alt="Class" width="32" height="32" >|DARTFLUTTERClass|DARTFLUTTER Class|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dartflutter/main/DARTFLUTTERMethodFunction.ico" alt="Method or Function" width="32" height="32"> |DARTFLUTTERMethodFunction|DARTFLUTTER Method or Function|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dartflutter/main/DARTFLUTTERVariable.ico" alt="Variable" width="32" height="32"> |DARTFLUTTERVariable|DARTFLUTTER Variable|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dartflutter/main/DARTFLUTTERLambda.ico" alt="Lambda Function" width="32" height="32"> |DARTFLUTTERLambda|DARTFLUTTER Lambda Function|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dartflutter/main/DARTFLUTTERWidget.ico" alt="Widget" width="32" height="32"> |DARTFLUTTERWidget|DARTFLUTTER Widget|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dartflutter/main/DARTFLUTTERUntVariable.ico" alt="Untyped Variable" width="32" height="32"> |DARTFLUTTERUntVariable|DARTFLUTTER Untyped Variable|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dartflutter/main/DARTFLUTTERUntMethodFunction.ico" alt="Untyped Method or Function" width="32" height="32"> |DARTFLUTTERUntMethodFunction|DARTFLUTTER Untyped Method or Function|

 
This translates to the following in CAST Enlighten: 

<a name="links"></a>
# List of links between custom objects
| link type       | Caller type    | Callee type     | Comment                                                         | 
| ----------------|:---------------|:----------------|:----------------------------------------------------------------|
|includeLink      |SourceFile	   |DARTFLUTTERClass| 																   |   
|  		          |          	   |DARTFLUTTERAbstractClass| |   
|  		          |          	   |DARTFLUTTERMethodFunction| |   
|  		          |          	   |DARTFLUTTERVariable| |   
|  		          |          	   |DARTFLUTTERUntVariable| |   
|  		          |          	   |DARTFLUTTERUntMethodFunction| |   
|inheritExtendLink|DARTFLUTTERClass|DARTFLUTTERClass| |   
|  		          |          |DARTFLUTTERAbstractClass| |   
|accessLink|DARTFLUTTERMethodFunction|DARTFLUTTERClass| |   
|  		   |DARTFLUTTERUntMethodFunction          |DARTFLUTTERAbstractClass| |   
|callLink|DARTFLUTTERClass|DARTFLUTTERClass|Some searches to super calls and deep references from |
|  		          |          	   ||methods to their children variables are suppressed to  |
|  		          |          	   ||improve performances. They can be reactivated by means of  |
|  		          |          	   ||flags in Python sources.|   
|  		 |DARTFLUTTERAbstractClass|DARTFLUTTERMethodFunction||   
|  		 |DARTFLUTTERMethodFunction|DARTFLUTTERVariable||   
|  		 |DARTFLUTTERUntMethodFunction|DARTFLUTTERUntVariable||   
|  		 |DARTFLUTTERWidget|DARTFLUTTERUntMethodFunction| |   
|  		 |DARTFLUTTERLambda|| |   

<a name="linksother"></a>
# List of links with other  objects


<a name="graphical"></a>
# Sample graphical view in Enlighten


<a name="rules"></a>
# List of quality rules
| Rule ID       | Rule Name    |  
| ----------------|:---------------|
|2581102|Avoid initializers in abstract fields DARTFLUTTER|
|2581104|Avoid invoking abstract members (DARTFLUTTER)|
|2581106|Avoid exports with the same name (DARTFLUTTER)|
|2581108|Avoid ambiguous extension member access (DARTFLUTTER)|
|2581110|Avoid ambiguous import (DARTFLUTTER)|
|2581112|Avoid ambiguous literals in arguments (map or set) (DARTFLUTTER)|
|2581114|Avoid simultaneously using literals having map and set types (DARTFLUTTER)|
|2581116|Avoid argument type that can't be assigned to the parameter type (DARTFLUTTER)|
|2581118|Avoid to assign argument type to the parameter type 'Function(Object) or 'Function(Object, StackTrace) (DARTFLUTTER)|
|2581120|Avoid redirecting constructor with an 'assert' initializer (DARTFLUTTER)|
|2581122|Asset directory must be present (DARTFLUTTER)|
|2581124|Asset file must be present (DARTFLUTTER)|
|2581126|The value of the 'asset' field is expected to be a list of relative file paths (DARTFLUTTER)|
|2581128|Assets are required to be file paths (strings) (DARTFLUTTER)|
|2581130|Avoid to assign value to a constant variables (DARTFLUTTER)|
|2581132|Avoid to use as a setter because it's final (DARTFLUTTER)|
|2581134|Avoid to set final variable more then once (DARTFLUTTER)|
|2581136|Class must have a reference to a setter (DARTFLUTTER)|
|2581138|Avoid to assign value to a Function (DARTFLUTTER)|
|2581140|Avoid to assign value to a Methods (DARTFLUTTER)|
|2581142|Avoid to assign value to a types (DARTFLUTTER)|
|2581144|Avoid to use async for-in loop whose body isn't marked as being either async or async (DARTFLUTTER)|
|2581146|Avoid global state (DARTFLUTTER)|
|2581148|Avoid to use 'await' expression in a 'late' local variable's initializer (DARTFLUTTER)|
|2581150|The body might complete normally, causing 'null' to be returned, but the return type is a potentially non-nullable type (DARTFLUTTER)|
|2581152|Avoid to use break label inside a switch statement that is associated with another case clause (DARTFLUTTER)|
|2581154|Avoid to use built-in identifier as a type (DARTFLUTTER)|
|2581156|Avoid to use built-in identifier as a prefix name (DARTFLUTTER)|
|2581158|The last statement of the 'case' should be 'break', 'continue', 'rethrow', 'return', or 'throw' (DARTFLUTTER)|
|2581160|Avoid overriding the '==' operator in switch case expression type (DARTFLUTTER)|
|2581162|The switch case expression type must be a subtype of the switch expression type (DARTFLUTTER)|
|2581164|Avoid to use in an 'as' expression a name that isn't a type (DARTFLUTTER)|
|2581166|Avoid to use Constant values from a deferred library as keys in a 'const' map literal (DARTFLUTTER)|
|2581168|A concrete class must have a method body (DARTFLUTTER)|
|2581170|Avoid to use a same name for a constructor and a static field in a class (DARTFLUTTER)|
|2581172|The class can't implement a generic interface multiple times if the type arguments are different (DARTFLUTTER)|
|2581174|Avoid to use a same name for a type variable and the class in which the type variable is defined (DARTFLUTTER)|
|2581176|Avoid to use a same name for a type variable and a member in a class (DARTFLUTTER)|
|2581178|Avoid to assign a same name for a type to a parameter of type in a const constructor (DARTFLUTTER)|
|2581180|Avoid to define the 'const' constructor if the field is initialized with a non-constant value (DARTFLUTTER)|
|2581182|Avoid to call a constant constructor from its superclass that isn't marked as const (DARTFLUTTER)|
|2581184|Avoid to define a const constructor for a class with non-final fields (DARTFLUTTER)|
|2581186|Avoid to create a deferred classes with 'const' (DARTFLUTTER)|
|2581188|Const variables must be initialized with a constant value (DARTFLUTTER)|
|2581190|Avoid to use constant values from a deferred library to initialize a 'const' variable (DARTFLUTTER)|
|2581192|Avoid to declare no static fields as const (DARTFLUTTER)|
|2581194|Avoid to override the '==' operator in the type of a key in a constant map (DARTFLUTTER)|
|2581196|Avoid not initialized constants (DARTFLUTTER)|
|2581198|Avoid to override the '==' operator in the type of an element in a constant set (DARTFLUTTER)|
|2581200|Avoid using other than list or a set in a spread, when list or set types are expected (DARTFLUTTER)|
|2581202|Avoid using other than map in this spread, when map type is expected (DARTFLUTTER)|
|2581204|Avoid using constructors not marked as 'const' (DARTFLUTTER)|
|2581206|Avoid to invoke a const constructor with an argument that isn't a constant expression (DARTFLUTTER)|
|2581208|Avoid to use a type parameter as a type argument in a constant constructor tearoff (DARTFLUTTER)|
|2581210|Avoid to use new or const specifying a name that isn't defined as a class (DARTFLUTTER)|
|2581212|Avoid code that can't be executed because execution will never reach the code [Dead Code] (DARTFLUTTER)|
|2581214|Avoid catch clauses after a 'catch (e)' or an 'on Object catch (e)' because will never reached [Dead Code] (DARTFLUTTER)|
|2581216|Avoid on-catch block after a catch clause that catches either the same type or a supertype of the clause's type [Dead Code] (DARTFLUTTER)|
|2581218|Avoid left operand null, so the right operand is never executed (DARTFLUTTER)|
|2581220|Avoid using default 'List' constructor when null safety is enabled (DARTFLUTTER)|
|2581222|Avoid to set default values in parameters in a function type (DARTFLUTTER)|
|2581224|Avoid to set din factory constructors that redirect to another constructor (DARTFLUTTER)|
|2581226|Avoid named parameter that has both the required modifier and a default value (DARTFLUTTER)|
|2581228|Imports of deferred libraries must hide all extensions (DARTFLUTTER)|
|2581230|Avoid to read a local variable that's marked as late before being assigned (DARTFLUTTER)|
|2581232|Avoid using non-map fields, when fields are expected to be map (DARTFLUTTER)|
|2581234|Avoid to use a key in a pubspec.yaml file that was deprecated (DARTFLUTTER)|
|2581236|Avoid to use deprecated library or class member in a different package (DARTFLUTTER)|
|2581238|Avoid to use deprecated library member or class member is used in the same package in which it's declared (DARTFLUTTER)|
|2581240|Avoid to use deprecated Extending 'Function' (DARTFLUTTER)|
|2581242|Avoid constructor with name already defined (DARTFLUTTER)|
|2581244|Avoid using names that are already defined elsewhere (DARTFLUTTER)|
|2581246|Avoid initialization of field by multiple parameters in the same constructor (DARTFLUTTER)|
|2581248|Avoid duplicated hidden name (DARTFLUTTER)|
|2581250|Avoid to ignore diagnostic because it's already being ignored (DARTFLUTTER)|
|2581252|Avoid duplicated import (DARTFLUTTER)|
|2581254|Avoid arguments that have the same name (DARTFLUTTER)|
|2581256|Avoid library already contains a part with the URI (DARTFLUTTER)|
|2581258|Avoid duplicated shown name (DARTFLUTTER)|
|2581260|Avoid two equal elements in a constant set literal (DARTFLUTTER)|
|2581262|Avoid two equal elements in a set literal (DARTFLUTTER)|
|2581264|Avoid two equal keys in a constant map literal (DARTFLUTTER)|
|2581266|Avoid two equal keys in a map literal (DARTFLUTTER)|
|2581268|Avoid a list literal that require one type argument or none with more than one type argument (DARTFLUTTER)|
|2581270|Avoid a list literal that require one type argument or none, but were found (DARTFLUTTER)|
|2581272|Avoid a list literal that require two type arguments or none, but found (DARTFLUTTER)|
|2581274|Avoid to export internal library (DARTFLUTTER)|
|2581276|Avoid to export a symbol defined in a legacy library from a library with null safety enabled (DARTFLUTTER)|
|2581278|Avoid export directive that references a part rather than a library (DARTFLUTTER)|
|2581280|Avoid to use expressions in a map literal (DARTFLUTTER)|
|2581282|Avoid extends clause which contains a name that is declared to be something other (DARTFLUTTER)|
|2581284|Avoid to use extension name as an expression (DARTFLUTTER)|
|2581286|Avoid to define extension static member and instance member with the same name (DARTFLUTTER)|
|2581288|Avoid to declare abstract in an extension (DARTFLUTTER)|
|2581290|Avoid to declare constructors in an extension (DARTFLUTTER)|
|2581292|Avoid to declare instance fields in an extension (DARTFLUTTER)|
|2581294|Avoid to declare in an extension members with the same name as a member declared by 'Object' (DARTFLUTTER)|
|2581296|Avoid o use extension override to access a static member from an extension (DARTFLUTTER)|
|2581298|Avoid to assign the argument to an extension override to the type being extended by the extension (DARTFLUTTER)|
|2581300|Avoid to use as the receiver of a cascade expression an extension overrides with no value (DARTFLUTTER)|
|2581302|Avoid to use extension override other than to access instance members (DARTFLUTTER)|
|2581304|Avoid using too many positional arguments (DARTFLUTTER)|
|2581306|Avoid wrong use of positional and named arguments (DARTFLUTTER)|
|2581308|Avoid to initialize the field twice in the same constructor (DARTFLUTTER)|
|2581310|Avoid to initialize the fields in the constructor if they are final and were already initialized at their declaration (DARTFLUTTER)|
|2581312|Avoid to initialize the fields in both the parameter list and the initializers (DARTFLUTTER)|
|2581314|Avoid to use formal parameters in factory constructors (DARTFLUTTER)|
|2581316|Avoid to assign the initializer type to the field type in a const constructor (DARTFLUTTER)|
|2581318|Avoid redirecting constructor with field initializer (DARTFLUTTER)|
|2581320|Avoid parameter type incompatible with the field type (DARTFLUTTER)|
|2581322|Avoid to set a new value if is final and was given a value when it was declared (DARTFLUTTER)|
|2581324|Avoid final variable not initialized (DARTFLUTTER)|
|2581326|Avoid more than one final variables not initialized (DARTFLUTTER)|
|2581328|Avoid value of the 'flutter' field different from a map (DARTFLUTTER)|
|2581330|Avoid the Iterable or Stream in a for-in loop that has an element type assigned to the loop variable (DARTFLUTTER)|
|2581332|Avoid type in a 'for' loop not implement (DARTFLUTTER)|
|2581334|Avoid for-in loop variable not 'const' (DARTFLUTTER)|
|2581336|Avoid arguments in a method tear-off on a receiver whose type is 'dynamic' (DARTFLUTTER)|
|2581338|Avoid return type of a getter that isn't a subtype of the type of the parameter of a setter with the same name (DARTFLUTTER)|
|2581340|Avoid functions marked 'async*' with no return type that is a supertype of 'Stream' for some type 'T'._ (DARTFLUTTER)|
|2581342|Avoid functions marked 'async' with no return type assignable to 'Future' (DARTFLUTTER)|
|2581344|Avoid functions marked 'sync*' with no return type that is a supertype of 'Iterable' (DARTFLUTTER)|
|2581346|Avoid name of classes and mixins that implement something other than a class or mixin (DARTFLUTTER)|
|2581348|Avoid single class specified more than once in an implements clause (DARTFLUTTER)|
|2581350|Avoid class listed in both the 'extends' and 'implements' clauses (DARTFLUTTER)|
|2581352|Avoid to access instance member in an initializer (DARTFLUTTER)|
|2581354|Avoid imported library which defines a top-level function named 'loadLibrary' that is hidden by deferring this library (DARTFLUTTER)|
|2581356|Avoid to import internal library (DARTFLUTTER)|
|2581358|Avoid a class which inherits two or more conflicting signatures for a member and doesn't provide an implementation that satisfies all the inherited signatures (DARTFLUTTER)|
|2581360|Avoid a constructor which initializes a field that isn't declared in the class containing the constructor (DARTFLUTTER)|
|2581362|Avoid to initialize static fields in a constructor (DARTFLUTTER)|
|2581364|Avoid field formal parameter in a constructor in a class that doesn't declare the field being initialized (DARTFLUTTER)|
|2581366|Avoid to use access operator to access a static member through an instance of the class (DARTFLUTTER)|
|2581368|Avoid to access Instance members from a factory constructor (DARTFLUTTER)|
|2581370|Avoid to access Instanc members from a static method (DARTFLUTTER)|
|2581372|Avoid to instantiate an abstract classes (DARTFLUTTER)|
|2581374|Avoid to instantiate Enums (DARTFLUTTER)|
|2581376|Avoid to instantiate type aliases that expand to a type parameter (DARTFLUTTER)|
|2581378|Avoid using integer literal as a double (DARTFLUTTER)|
|2581380|Avoid to rapresent an integer literal in 64 bits (DARTFLUTTER)|
|2581382|Avoid annotation that is using something that is neither a variable marked as const or the invocation of a const constructor (DARTFLUTTER)|
|2581384|Avoid using constant values from a deferred library in annotations (DARTFLUTTER)|
|2581386|Avoid using constant values from a deferred library as annotations (DARTFLUTTER)|
|2581388|Avoid to assign value of type to a variable of type (DARTFLUTTER)|
|2581390|Avoid publishable packages with dependencies (DARTFLUTTER)|
|2581392|Avoid extension overrides that not have exactly one argument: the value of 'this' in the extension method (DARTFLUTTER)|
|2581394|Avoid name of a factory constructor without the same as the name of the immediately enclosing class (DARTFLUTTER)|
|2581396|Avoid invalid concrete implementations (DARTFLUTTER)|
|2581398|Avoid using Inline function types for parameters in a generic function type (DARTFLUTTER)|
|2581400|Avoid using @literal annotation to anything other than a const constructor (DARTFLUTTER)|
|2581402|Avoid to apply the modifier to the body of a constructor (DARTFLUTTER)|
|2581404|Avoid to use setters in 'async', 'async*', or 'sync*' (DARTFLUTTER)|
|2581406|Avoid null receiver that's known to be non-nullable (DARTFLUTTER)|
|2581408|Avoid member of a class that overrides a member from a supertype (DARTFLUTTER)|
|2581410|Avoid Invalid reference to 'this' expression (DARTFLUTTER)|
|2581412|Avoid to return value of type by the 'onError' handler because it must be assignable to (DARTFLUTTER)|
|2581414|Avoid superclass call that aren't last in an initializer list (DARTFLUTTER)|
|2581416|Avoid using type paramete as a type argument in a list, map, or setting literal that is prefixed by const (DARTFLUTTER)|
|2581418|Avoid to use URI in a directive not conform to the syntax of a valid URI (DARTFLUTTER)|
|2581420|Avoid modifier in an extension (DARTFLUTTER)|
|2581422|Avoid to dereference expression whose value is always 'null' (DARTFLUTTER)|
|2581424|Avoid using member that is annotated with visibleForOverriding other than overriding (DARTFLUTTER)|
|2581426|Avoid to apply the @visibleForTemplate or @visibleForTesting annotation to a non-public declaration (DARTFLUTTER)|
|2581428|Avoid to apply the annotation 'visibleForOverriding' to a public instance member that can be overridden (DARTFLUTTER)|
|2581430|Avoid to use extension override to invoke a function but the extension doesn't declare a call method (DARTFLUTTER)|
|2581432|Avoid function invocation with name defined as something other than a function (DARTFLUTTER)|
|2581434|Avoid function invocation with name which isn't the name of a function, or when the expression computing the function doesn't compute a function (DARTFLUTTER)|
|2581436|Avoid reference label declared in an outer method (DARTFLUTTER)|
|2581438|Avoid to reference an undefined label (DARTFLUTTER)|
|2581440|Avoid class that has at least one const constructor and also has a field marked both late and final (DARTFLUTTER)|
|2581442|Avoid using late final local variable already assigned (DARTFLUTTER)|
|2581444|Avoid to assign an element type to a list type (DARTFLUTTER)|
|2581446|Avoid the first positional parameter of a function named main that is not a supertype of List<String> (DARTFLUTTER)|
|2581448|Avoid function 'main' with one or more required named parameters (DARTFLUTTER)|
|2581450|Avoid function 'main' with more than two required positional parameters (DARTFLUTTER)|
|2581452|Avoid declaration named 'main' that is not a function (DARTFLUTTER)|
|2581454|Avoid map entries not used in a map literal (DARTFLUTTER)|
|2581456|Avoid to assign element type to the map key type (DARTFLUTTER)|
|2581458|Avoid to assign element type to the map value type (DARTFLUTTER)|
|2581460|All required libraries must be present (DARTFLUTTER)|
|2581462|The parameter can't have a value of 'null' because of its type, but the implicit default value is 'null' (DARTFLUTTER)|
|2581464|Switch statement options must match all enum elements (DARTFLUTTER)|
|2581466|All required fields bust be present (DARTFLUTTER)|
|2581468|The named parameter is required, but there's no corresponding argument (DARTFLUTTER)|
|2581470|All required parameters must be present (DARTFLUTTER)|
|2581472|Avoid functions without 'return' statement, when a return type has been defined (DARTFLUTTER)|
|2581474|Avoid methods having with incompatible signatures with their super-abstract (DARTFLUTTER)|
|2581476|Avoid classes without a concrete implementation of the super-invoked member (DARTFLUTTER)|
|2581478|Avoid mixin with classes having incompatible superclass constraints (DARTFLUTTER)|
|2581480|Avoid classes with constructors to be used as a mixin (DARTFLUTTER)|
|2581482|Avoid using class extending other than 'Object' to be used as a mixin (DARTFLUTTER)|
|2581484|Avoid instantiating mixins (DARTFLUTTER)|
|2581486|Classes can only mix in mixins and classes (DARTFLUTTER)|
|2581488|Avoid using sealed classes as mixin constraints (DARTFLUTTER)|
|2581490|Only classes and mixins can be used as superclass constraints (DARTFLUTTER)|
|2581492|Avoid constructors with more than one 'super' initializer (DARTFLUTTER)|
|2581494|Avoid classes having one or more of its instance fields non-final, when annotated as '@immutable' (DARTFLUTTER)|
|2581496|Avoid methods that don't invoke the overriden method, when that method is annotated as '@mustCallSuper' (DARTFLUTTER)|
|2581498|Avoid assigning non-string values to fields that are required to be string (DARTFLUTTER)|
|2581500|Avoid invoking unnamed constructors on classes that doesn't have any (DARTFLUTTER)|
|2581502|Annotation creation must have proper arguments (DARTFLUTTER)|
|2581504|Avoid undefined types in method declaration that cannot be inferred due to overriding constraints (DARTFLUTTER)|
|2581506|Concrete implementation of a member is required when inheriting from abstract classes (DARTFLUTTER)|
|2581508|Avoid conditional expressions not having a static type of 'bool' (DARTFLUTTER)|
|2581510|Conditional expression in an assert must be of type 'bool' (DARTFLUTTER)|
|2581512|Negation operand must have a static type of 'bool' (DARTFLUTTER)|
|2581514|All operands of logical operators must be assignable to 'bool' (DARTFLUTTER)|
|2581516|This instance creation must be 'const', because the constructor is marked as '@literal' (DARTFLUTTER)|
|2581518|Annotation creation can only call a const constructor (DARTFLUTTER)|
|2581520|Case expressions must be constant (DARTFLUTTER)|
|2581522|Constant values from a deferred library can't be used as a case expression (DARTFLUTTER)|
|2581524|The default value of an optional parameter must be constant (DARTFLUTTER)|
|2581526|Constant values from a deferred library can't be used as a default parameter value (DARTFLUTTER)|
|2581528|The values in a const list literal must be constants (DARTFLUTTER)|
|2581530|The elements in a const map literal must be constant (DARTFLUTTER)|
|2581532|The keys in a const map literal must be constant (DARTFLUTTER)|
|2581534|The values in a const map literal must be constant (DARTFLUTTER)|
|2581536|The values in a const set literal must be constants (DARTFLUTTER)|
|2581538|The generative constructor is expected, but a factory was found (DARTFLUTTER)|
|2581540|Factory bodies can't use 'async', 'async*', or 'sync*' (DARTFLUTTER)|
|2581542|The name isn't a type so it can't be used as a type argument (DARTFLUTTER)|
|2581544|The name isn't a type and can't be used in an on-catch clause (DARTFLUTTER)|
|2581546|The return type of the operator []= must be 'void' (DARTFLUTTER)|
|2581548|The return type of the setter must be 'void' or absent (DARTFLUTTER)|
|2581550|Avoid using undefined types (DARTFLUTTER)|
|2581552|The non-nullable local variable must be assigned before it can be used (DARTFLUTTER)|
|2581554|Avoid using undefined binary operators (DARTFLUTTER)|
|2581556|All expected positional argument(s) must be provided in a method or function invocation (DARTFLUTTER)|
|2581558|Non-nullable instance field must be initialized (DARTFLUTTER)|
|2581560|Non-nullable variables must be initialized (DARTFLUTTER)|
|2581562|Spread elements in list or set literals must implement 'Iterable' (DARTFLUTTER)|
|2581564|Spread elements in map literals must implement 'Map' (DARTFLUTTER)|
|2581566|Avoid calling methods with a null argument for the non-nullable type argument (DARTFLUTTER)|
|2581568|Avoid using potentially nullable types in an 'on' clause when not valid to throw a nullable expression (DARTFLUTTER)|
|2581570|Avoid classes extending a nullable type (DARTFLUTTER)|
|2581572|Avoid classed or mixins that can't implement a nullable type (DARTFLUTTER)|
|2581574|Avoid mixins that can't have a nullable type as a superclass constraint (DARTFLUTTER)|
|2581576|Avoid classes or mixins that can't mix in a nullable type (DARTFLUTTER)|
|2581578|Avoid including types in the superclass constraints more than once (DARTFLUTTER)|
|2581580|Avoid optional parameters when defining an operator (DARTFLUTTER)|
|2581582|Avoid fields that don't override an inherited getter or setter when @override is specified (DARTFLUTTER)|
|2581584|Avoid librares including files that are part of different libraries (DARTFLUTTER)|
|2581586|Avoid including parts without 'part-of' directive (DARTFLUTTER)|
|2581588|Avoid using library names when URI are expected in the 'part-of' directive (DARTFLUTTER)|
|2581590|Avoid paths that do not exist (DARTFLUTTER)|
|2581592|Avoid paths that are not compliant with POSIX-style (DARTFLUTTER)|
|2581594|Directories must contain a pubspec file when needed (DARTFLUTTER)|
|2581596|Avoid using import prefixes that are not followed by '.' (DARTFLUTTER)|
|2581598|Avoid conflicting private names in mixins (DARTFLUTTER)|
|2581600|Avoid named parameters that start with an underscore (DARTFLUTTER)|
|2581602|Avoid compile-time constant expressions that depend on themselves (DARTFLUTTER)|
|2581604|Avoid using constructors that redirect to themselves either directly or indirectly (DARTFLUTTER)|
|2581606|Avoid artifacts with recursive inheritance (DARTFLUTTER)|
|2581608|Avoid redirecting to constructors that are not defined (DARTFLUTTER)|
|2581610|Avoid using generative constructors that redirect to a factory constructors (DARTFLUTTER)|
|2581612|Avoid using constructors redirecting to constructors with incompatible parameters (DARTFLUTTER)|
|2581614|Avoid using constructors redirecteding to constructors with incompatible return type (DARTFLUTTER)|
|2581616|Avoid using constructors redirecting to methods that are not constructors themselves (DARTFLUTTER)|
|2581618|Avoid using const constructors redirecteding to constructors not marked as const (DARTFLUTTER)|
|2581620|Avoid redirecting constructor that redirect to a type alias that expands to a type parameter (DARTFLUTTER)|
|2581622|Avoid local variable that can't be referenced before they are declared (DARTFLUTTER)|
|2581624|Rethrow statements must be inside of catch clauses (DARTFLUTTER)|
|2581626|Avoid using constructors that return values (DARTFLUTTER)|
|2581628|Avoid returning a value from a generator function that uses the 'async*' or 'sync*' modifier (DARTFLUTTER)|
|2581630|Avoid using return values with incompatible types in expressions or assignments (DARTFLUTTER)|
|2581632|Avoid using incompatible return types in closures (DARTFLUTTER)|
|2581634|Functions must always return values when a return type is declared (DARTFLUTTER)|
|2581636|The use of an as expression in a constant expression wasn't supported until version 2.3.2, but the code is required to be able to run on earlier versions (DARTFLUTTER)|
|2581638|Avoid classes exported from 'dart:core' until version 2.1, when code is required to be able to run on earlier versions (DARTFLUTTER)|
|2581640|Avoid using logical operators for 'bool' operands in a constant context, since the code is required to be able to run on versions earlier than 2.3.2 (DARTFLUTTER)|
|2581642|Tearing off a constructor requires the 'constructor-tearoffs' language feature (DARTFLUTTER)|
|2581644|Avoid using the operator '==' for non-primitive types, since this code is required to be able to run on versions earlier than 2.3.2 (DARTFLUTTER)|
|2581646|Avoid using extension methods, since this code is required to be able to run on versions earlier than 2.6.0 (DARTFLUTTER)|
|2581648|Avoid using the operator '>>>', since this code is required to be able to run on versions earlier than 2.14.0 (DARTFLUTTER)|
|2581650|Avoid using 'is' expression in a constant context, since this code is required to be able to run on versions earlier than 2.3.2 (DARTFLUTTER)|
|2581652|Avoid using 'Never' type, since this code is required to be able to run on versions earlier than 2.12.0 (DARTFLUTTER)|
|2581654|Avoid using set literals, since this code is required to be able to run on versions earlier than 2.2 (DARTFLUTTER)|
|2581656|Avoid using 'for', 'if', and 'spread' elements, since this code is required to be able to run on versions earlier than 2.3.0 (DARTFLUTTER)|
|2581658|Avoid using 'if' and 'spread' elements, since this code is required to be able to run on versions earlier than 2.5.0 (DARTFLUTTER)|
|2581660|Avoid elements in a set literal with type that is incompatible with the type of the set (DARTFLUTTER)|
|2581662|The prefix of a deferred import can't be used in other import directives (DARTFLUTTER)|
|2581664|Avoid accessing instance member using static access (DARTFLUTTER)|
|2581666|Classes and mixins can't implement deferred classes (DARTFLUTTER)|
|2581668|Avoid incompatible superclass constraints (DARTFLUTTER)|
|2581670|Avoid extending, mixing in, or implementing sealed classes (DARTFLUTTER)|
|2581672|Avoid using 'super' keyword extensions (DARTFLUTTER)|
|2581674|Avoid invalid contexts for 'super' invocation (DARTFLUTTER)|
|2581676|Avoid redirecting constructor with 'super' initializers (DARTFLUTTER)|
|2581678|Avoid implementing type alias that expands to a type parameter (DARTFLUTTER)|
|2581680|Avoid using switch expression types that are incompatible with the type of case expressions (DARTFLUTTER)|
|2581682|Avoid torning off generative constructors of abstract classes (DARTFLUTTER)|
|2581684|Avoid using types of thrown expression that cannot be assignable to 'Object' (DARTFLUTTER)|
|2581686|The type of can't be inferred because it depends on itself through the cycle: (DARTFLUTTER)|
|2581688|Typedefs can't reference themselves directly or recursively via another typedef (DARTFLUTTER)|
|2581690|Deferred types can't be used in a declaration, cast, or type test (DARTFLUTTER)|
|2581692|Avoid arguments that don't conform to the bound of the type parameter (DARTFLUTTER)|
|2581694|Avoid tests for non-null done not using '!= null' (DARTFLUTTER)|
|2581696|Avoid static members that reference type parameters of the class (DARTFLUTTER)|
|2581698|Type parameters can't be supertypes of their upper bound (DARTFLUTTER)|
|2581700|Right-hand part of 'is' expressions must be a type (DARTFLUTTER)|
|2581702|Avoid undefined artifacts in an 'is' expression (DARTFLUTTER)|
|2581704|Nullable expressions can't be used as conditions (DARTFLUTTER)|
|2581706|Avoid undefined names used as an annotation (DARTFLUTTER)|
|2581708|Avoid using undefined classes (DARTFLUTTER)|
|2581710|Avoid invoking superclass constructors when they are not defined (DARTFLUTTER)|
|2581712|Avoid using unreferred names for enum constants (DARTFLUTTER)|
|2581714|Avoid undefined getters for extensions (DARTFLUTTER)|
|2581716|Avoid undefined methods for extensions (DARTFLUTTER)|
|2581718|Avoid undefined operators for extensions (DARTFLUTTER)|
|2581720|Avoid undefined setters for extensions (DARTFLUTTER)|
|2581722|Avoid referring to undefined or unaccessible functions (DARTFLUTTER)|
|2581724|Avoid using getters that are not defined for the function type (DARTFLUTTER)|
|2581726|Avoid using hide combinators including names that aren't defined by the library being imported (DARTFLUTTER)|
|2581728|Avoid using undefined names (DARTFLUTTER)|
|2581730|Avoid undefined name 'await' in function body not marked with 'async' (DARTFLUTTER)|
|2581732|Avoid using methods that aren't defined for the function type (DARTFLUTTER)|
|2581734|Avoid using undefined named parameters (DARTFLUTTER)|
|2581736|Avoid using operators that aren't defined for the type (DARTFLUTTER)|
|2581738|Avoid identifier being referenced through the prefix, but not defined in any of the libraries imported using that prefix (DARTFLUTTER)|
|2581740|Avoid undefined parameters in @UnusedResult.unless (DARTFLUTTER)|
|2581742|Avoid using setter that aren't defined for the function type (DARTFLUTTER)|
|2581744|Avoid show combinators including names from librares not exporting members with the shown names (DARTFLUTTER)|
|2581746|Avoid undefined super member (DARTFLUTTER)|
|2581748|Avoid unnecessary casts (DARTFLUTTER)|
|2581750|Avoid unnecessary dev dependencies (DARTFLUTTER)|
|2581752|Avoid unnecessary imports (DARTFLUTTER)|
|2581754|Avoid unnecessary 'noSuchMethod' declaration (DARTFLUTTER)|
|2581756|Avoid using '!' operator when it has no effect (DARTFLUTTER)|
|2581758|Avoid using 'always false' conditions (DARTFLUTTER)|
|2581760|Avoid unnecessary '?'operators (DARTFLUTTER)|
|2581762|Avoid unnecessary type checks (DARTFLUTTER)|
|2581764|Static members from supertypes must be qualified by the name of the defining type (DARTFLUTTER)|
|2581766|Static members from the extended type or one of its superclasses must be qualified by the name of the defining type (DARTFLUTTER)|
|2581768|Avoid using 'catch' clause when exception variable is not used (DARTFLUTTER)|
|2581770|Avoid using stack trace variable when it isn't used (DARTFLUTTER)|
|2581772|Avoid using optional parameters if they are never referenced (DARTFLUTTER)|
|2581774|Avoid unused values of fields (DARTFLUTTER)|
|2581776|Avoid unused imports (DARTFLUTTER)|
|2581778|Avoid unused labels (DARTFLUTTER)|
|2581780|Avoid unused local variables (DARTFLUTTER)|
|2581782|Function return values should be used when function is annotated with @useResult (DARTFLUTTER)|
|2581784|Avoid unused names in show combinators (DARTFLUTTER)|
|2581786|Avoid targets of URI that don't exist (DARTFLUTTER)|
|2581788|Avoid targets of URI that haven't been generated (DARTFLUTTER)|
|2581790|URIs can't use string interpolation (DARTFLUTTER)|
|2581792|Dart native extensions are deprecated and aren't available in Dart 2.15 (DARTFLUTTER)|
|2581794|Avoid expressions having a type of 'void' (DARTFLUTTER)|
|2581796|Avoid assigning value to a const with incompatible type (DARTFLUTTER)|
|2581798|Avoid using operators with wrong number of parameters (DARTFLUTTER)|
|2581800|Setters must declare exactly one required positional parameter (DARTFLUTTER)|
|2581802|Avoid declaring types with type parameters when type arguments were given (DARTFLUTTER)|
|2581804|Avoid providing type arguments after the name of a named constructor (DARTFLUTTER)|
|2581806|Avoid providing type arguments when the extension is declared with type parameters (DARTFLUTTER)|
|2581808|Avoid providing type arguments when the method is declared with type parameters (DARTFLUTTER)|
|2581810|Yield statements must be in a generator function (one marked with either 'async*' or 'sync*') (DARTFLUTTER)|
|2581902|Avoid using untyped variables (DARTFLUTTER)|
|2581904|Avoid creating class instance objects with 'new' (DARTFLUTTER)|
|2581906|Avoid instantiations inside loops (DARTFLUTTER)|
|2581908|Avoid empty catch blocks (DARTFLUTTER)|
|2581910|Avoid directly throwing instance of undefined or Exception class (DARTFLUTTER)|
|2581912|Avoid using untyped functions (DARTFLUTTER)|
|2581914|Avoid using hard-coded IP address  or URIs (DARTFLUTTER)|




<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.

## Version 1.0.1 Release Notes
* Fixed issues to make it compatible with latest AIP Core and AIP Console.

## Version 1.0.2 Release Notes
* Fixed issues to make it compatible with latest AIP Core and AIP Console.

## Version 1.0.3 Release Notes
* fixed issues for debugging and optimization

## Version 1.0.5 Release Notes
* mapping of rules on ISO 5055
