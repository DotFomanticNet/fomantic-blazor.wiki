# Component 
A component is a self-contained chunk of user interface (UI), such as UI element ,  dialog, or form. A component includes HTML markup and the processing logic required to inject data or respond to UI events. Components are flexible and lightweight. They can be nested, reused, and shared among projects. 

## Component Base 
All Fomantic Component Should inherit from `FomanticComponentBase` Or `FomanticComponentWithContentBase` which contains a basic functions for the component such as : 
* RootElement : is a reference of the component container/root element 
* JsRuntime : is a service which enable component to interop with JavaScript
* JQueryElementRef : is a service which enable component to interop with root element jQuery object 
* IsHidden Property  : as all component need to have a property that controls its visibility on screen  
* CssClass : a string which carries all css classes that provided by the component itself  or its features or its extensions 