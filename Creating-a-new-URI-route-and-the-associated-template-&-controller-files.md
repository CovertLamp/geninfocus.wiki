# 2) Adding a template and controller file for a URL & Mobile testing#

Prerequisites for development:
 - http://meteorjs.com
 - some Javascript programming knowledge

**Start the app locally**

Start the app in a terminal console.

`meteor`

This will perform some operations which will take about 30 seconds on average before your web stack is available. It will start the Meteor full stack (it has a frontend, backend, and built-in Mongo database).


**Develop locally on a full stack!**

Visit `http://localhost:3000/` once Meteor has loaded.

NOTE: All angular files must end in `.ng.html` so that Meteor recognizes it as an Angular document and not regular HTML file.

Open `./client/routes.js`

NOTE: Add your `.state()` to the **$stateProvider before the /registration state** because the last state must end in a semicolon.


        .state('myNewPage', {
        url: '/myNewPage',
        templateUrl: 'client/myNewPage/myNewPage.ng.html',
        controller: 'MyNewPageCtrl'//Caps for every word
        })


Save the `routes.js` file.

###Create the files for your new page###

**Create directory /client/myNewPage/**

**Create /client/myNewPage/myNewPageController.js**

    angular.module("myapp").controller("MyNewPageCtrl", ['$scope', '$meteor', '$rootScope', '$state',function($scope, $meteor, $rootScope, $state){ /**add your code here, if any **/});


    
**Create /client/myNewPage/myNewPage.html**

    <!-- pages must end in .ng.html to be treated as AngularJS code by Angular-Meteor //-->
    <div class="ui page grid main">
    <div class="row">
    <div class="column padding-reset">
    <div class="ui one column grid">
    <!-- This is a bare minimum template using the Semantic UI CSS Framework //-->
    </div>
    </div>
    </div>

####That's it!####
Verify your new URL works at http://localhost:3000/myNewPage

See the youtube playlist [video #2](http://youtu.be/gEcZ_wrrTvk) in the README.md for a visual tutorial of this example.