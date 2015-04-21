### Expressions of angular
http://docs.angularjs.org/guide/expression.

The controller function is called with the $scope variable. This variable represents
the scope the controller is responsible for. All properties of the $scope variable are
magically bound to variables of the same name in the HTML template. As you can see,
the temperature is simply set to 17 and the manipulation done inside this controller
gets synchronized to the template by Angular. The reverse is also true; when a variable
is changed in the template, it also gets synced to the controller. Angular has added a
two-way binding between the JavaScript code and the HTML template, as shown in

### I was introduced to routes 
The navigationmenu just refers to routes using hashbangs (#!). The following manual can help
you use the HTML5 History API and allow correct indexing using search engine
bots: http://docs.angularjs.org/guide/dev_guide.services.$location.

First the module is initialized with the name from the template tempApp. The empty
array after the module name can contain dependencies for the module. Then the
module is configured using $routeProvider as a dependency, which is used to
redirect a URI to a partial HTML template using a specific controller. The notation of
the controllers has also significantly changed. They are now contained in the module
as a property. While defining the controllers as a function in the global scope will
still work fine, .controller is the recommended way of writing Angular modules.
As before, the temp controller is still depending on $scope to be present inside
the function.

### I was introduced to filters
There are several filters included with Angular, but it is simple to
create your own filters.

