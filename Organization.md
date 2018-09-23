# Cat Chat Organization

[App Module](#app-module-(`src/app/root-module/`))  
[UI Module](#ui-module-(`src/app/ui-module/`))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Container Components](#container-components)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[View Components](#view-components)  
[Network Modules](#network-modules)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Group Chats Module](#group-chats-module-(`src/app/group-chats-module/`))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Like Message Module](#like-message-module-(`src/app/like-message-module/`))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[User Module](#user-module-(`src/app/user-module/`))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Web Socket Module](#web-socket-module-(`src/app/web-socket-module/`))  

## Modules

Cat Chat's code is organized into a collection of Angular modules. 

## App Module (`src/app/root-module/`)

App Module is the root module for the application. It contains the component that is bootstrapped at application launch, along with any services that should be made global to the application. 

Since this is our root module, we also import certain external modules here that are needed throughout the rest of our application; prime examples being:

* `NgxsModule.forRoot()`
* `BrowserModule`

The AppComponent class that gets instantiated at application launch retrieves the user's authentication token from the body of the html page, and updates the value held in AuthService. It then passes execution on to the UI module.

## UI Module (`src/app/ui-module/`)

This is where all of the UI related Angular components of the application live. The components in this module are broken up into two types: 

#### Container Components
File Extension: `*.container.*`  
Container components are used to separate UI related code from the NGXS code. Containers use selectors to obtain Observable state from the store, and disptach actions to the store to alert the application to user events.  
Containers can created many view components in their HTML template.

#### View Components  
File Extension: `*.component.*`  
View components create the UI layer of the application. They typically contain HTML and Angular elements in their HTML template, along with the occassional container component. Since these components create the UI layer, they are also styled via a bundled `.less` file.  
View components are completely ignorant of NGXS, services, and GroupMe in general. They accept a variety of `@Input()` parameters, which they display and style, and emit a variety of `@Output()` events in response to user actions.

## Network Module

For lack of a better term I'm calling these network modules, as they are responsible for communicating with GroupMe and storing the resulting information in the NGXS store, either by way of HTTP requests or websocket messages. These modules are largely organized based on GroupMe's API endpoint organization, which is why the [Like Message Module](#like-message-module-(`/src/app/like-message-module/`)) is its own separate module and not bundled with the rest of the messaging functionality; this was an odd design decision on GroupMe's part but to each their own I guess...

### Group Chats Module (`/src/app/group-chats-module/`)

### Like Message Module (`/src/app/like-message-module/`)

### User Module (`/src/app/user-module/`)

### Web Socket Module (`/src/app/web-socket-module/`)