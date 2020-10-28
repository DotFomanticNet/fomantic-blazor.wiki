# Component 
A component is a self-contained chunk of user interface (UI), such as UI element ,  dialog, or form. A component includes HTML markup and the processing logic required to inject data or respond to UI events. Components are flexible and lightweight. They can be nested, reused, and shared among projects. 

## Component Base 
All fomantic component should inherit from [`FomanticComponentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentBase.razor.cs) Or [`FomanticComponentWithContentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentWithContentBase.razor.cs) which contains a basic functions for the component such as : 
* `RootElement` : is a reference of the component container/root element 
* `JsRuntime` : is a service which enable component to interop with JavaScript
* `JQueryElementRef` : is a service which enable component to interop with root element jQuery object 
* `IsHidden` Property  : as all component need to have a property that controls its visibility on screen  
* `CssClass` : a string which carries all CSS classes that provided by the component itself  or its [features](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Component-Feature) or its [extensions](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Extension-and-Extension-Component)
* `ChildContent` : is the default content inside the component and its only exist if component inherits [`FomanticComponentWithContentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentWithContentBase.razor.cs)