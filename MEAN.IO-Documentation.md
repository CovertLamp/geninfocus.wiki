### MEAN.IO

If you have not already, you might want to start with the [documentation from the Mean.io project.](http://mean.io)

After that, the tips below from our own project team will make more sense..

###How to add a Bower package to your custom "MEAN" package.

cd packages/custom/`registration` (where `registration` is your custom MEAN.IO package created via CLI).

`bower install api-check angular-formly angular-formly-templates-bootstrap --save`

In your packages/custom/`registration`/app.js:

Inside of your `Registration.register(...);`

>You do this instead of including/requiring

    Registration.aggregateAsset('js', '../lib/api-check/dist/api-check.js', {weight: 1});
    Registration.aggregateAsset('js', '../lib/angular-formly/dist/formly.js', {weight:2});
    Registration.aggregateAsset('js', '../lib/angular-formly-templates-bootstrap/dist/angular-formly-templates-bootstrap.js', {weight:3});


And in your controller, include it (e.g. ***formly***, ***formlyBootstrap***) like you normally would do for Angular 1:

        angular.module('mean.registration').controller('RegistrationController', ['$scope', 'Global', 'Registration', 'formly', 'formlyBootstrap',
            function($scope, Global, Registration, formly, formlyBootstrap) {
        ...
          }
        ]);