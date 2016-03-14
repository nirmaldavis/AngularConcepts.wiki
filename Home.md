Welcome to the AngularConcepts wiki!

##Change in angular control using style##

Some angular examples shows controller with `$scope` and some use without $scope and use `this` .

And there are html template use controller properties and methods directly and some examples use ` contoller as ctrl` and refer properties and method with `ctrl.property` and `ctrl.method()`

![Ctrl As](https://github.com/nirmaldavis/AngularConcepts/blob/master/CtrlAs.jpg)


Reference : AngularJS: "Controller as" or "$scope"? @ http://codetunnel.io/angularjs-controller-as-or-scope/

## Data Binding

Angular provides easy data binding between view and model
![Data Binding](https://docs.angularjs.org/img/guide/concepts-databinding1.png)

## Controller

Angular provides a controller to specifically handle the view updates

![Controller to update view](https://docs.angularjs.org/img/guide/concepts-databinding2.png)

Reference : Angular Conceptual Overview @ https://docs.angularjs.org/guide/concepts

## View-independent business logic: Services

When the application grows it is a good practice to move view-independent logic from the controller into a service, so it can be reused by other parts of the application as well

But how does the controller get a hold of the now separated function?

This is where Dependency Injection comes into play. Dependency Injection (DI) is a software design pattern that deals with how objects and functions get created and how they get a hold of their dependencies. Everything within Angular (directives, filters, controllers, services, ...) is created and wired using dependency injection. Within Angular, the DI container is called the injector.

To use DI, there needs to be a place where all the things that should work together are registered. In Angular, this is the purpose of the modules. When Angular starts, it will use the configuration of the module with the name defined by the ng-app directive, including the configuration of all modules that this module depends on.

![Factory - Provides view independent business logic](https://docs.angularjs.org/img/guide/concepts-module-service.png)