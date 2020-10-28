# Component 
A component is a self-contained chunk of user interface (UI), such as UI element ,  dialog, or form. A component includes HTML markup and the processing logic required to inject data or respond to UI events. Components are flexible and lightweight. They can be nested, reused, and shared among projects. 

## Component Base 
All fomantic component should inherit from [`FomanticComponentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentBase.razor.cs) Or [`FomanticComponentWithContentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentWithContentBase.razor.cs) which contains a basic functions and properties for the component such as : 
##### In [`FomanticComponentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentBase.razor.cs)
* `RootElement` : is a reference of the component container/root element 
* `JsRuntime` : is a service which enable component to interop with JavaScript
* `JQueryElementRef` : is a service which enable component to interop with root element jQuery object 
* `IsHidden` Property  : as all component need to have a property that controls its visibility on screen  
* `CssClass` : a string which holds all CSS classes that provided by the component itself and its [features](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Component-Feature) and its [extensions](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Extension-and-Extension-Component)
* `RenderBeforeRootElementFragments()` a method that renders all component ui fragments that should render **before component `RootElement`** which provided by the component itself and its [features](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Component-Feature) and its [extensions](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Extension-and-Extension-Component) 
* `RenderAfterRootElementFragments()` a method that renders all component ui fragments that should render **after component `RootElement`** which provided by the component itself  and its [features](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Component-Feature) and its [extensions](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Extension-and-Extension-Component) 

##### In both [`FomanticComponentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentBase.razor.cs) and [`FomanticComponentWithContentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentWithContentBase.razor.cs)
* `ChildContent` : is the default content inside the component and its only exist if component inherits [`FomanticComponentWithContentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentWithContentBase.razor.cs)
* `RenderContent()` a method that renders `ChildContent` and all fragments (before and after content) which provided by the component itself  and its [features](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Component-Feature) and its [extensions](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Extension-and-Extension-Component) 
* `RenderBeforeContentFragments()` a method that renders all component ui fragments that should render **before component inner content** which provided by the component itself and its [features](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Component-Feature) and its [extensions](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Extension-and-Extension-Component) 
* `RenderAfterContentFragments()` a method that renders all component ui fragments that should render **after component inner content** which provided by the component itself and its [features](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Component-Feature) and its [extensions](https://github.com/ahmed007boss/fomantic-blazor/wiki/Creating-Extension-and-Extension-Component) 

### Example Component 
#### One Element Component 
A type of component which does not contains any content like [Icon ](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/Components/BasicComponents/IconComponent/Icon.razor) component ,Below example inherits [`IconBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/Components/BasicComponents/IconComponent/IconBase.cs) which inherits [`FomanticComponentBase`](https://github.com/ahmed007boss/fomantic-blazor/blob/main/src/Fomantic.Blazor.UI/FomanticBase/FomanticComponentBase.razor.cs)  
```csharp

@namespace Fomantic
@using Fomantic.Blazor.UI
@inherits IconBase

@*before root element fragments that provided by component features and extensions*@
@RenderBeforeRootElementFragments()

  @*the root element of the component*@
  @*CssClass represent all CSS classes that provided by the component itself and its feature and extensions*@
  @*GetRootElementAttributes() returns all root element attributes classes that provided by the component itself and its feature and extensions*@
  @*root element should be captured into RootElement by @ref *@
  <i @ref="RootElement" @attributes='GetRootElementAttributes()' class="@CssClass" />

@*after root element fragments that provided by component features and extensions*@
@RenderAfterRootElementFragments()

```