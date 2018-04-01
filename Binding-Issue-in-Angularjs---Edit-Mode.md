Hello

I am using select-2 in on of my Angular JS project by using below directive and the latest version of Select-2

It works fine when I load the empty form and when the user selects the input, whereas, when I am trying to open this form in edit mode, we found out that sometimes binding does not work.

**Cause:**

I observed that issue only occurs when listing data [ng-options] comes after ng-model data, in this case, select-2 actually recreates the dropdown by destroying the existing object.

I tried to save ngModel data before recreation but I don't understand how it becomes undefined before.

It works smoothly if listing data comes before ng-model



`.directive("select2", function($timeout, $parse) {`
    `return {`
        `restrict: 'AC',`
        `require: 'ngModel',`
        `link: function(scope, element, attrs, ctrl) {`
            `function isEmpty(value) {`
                `return angular.isUndefined(value) || (angular.isArray(value) && value.length === 0) || value === '' || value === null || value !== value;`
            `}`

            element.on('select2:close', function(evt) {
                var ngModelGet = $parse(attrs.ngModel); //get a function which will return its value
                var val = ngModelGet(scope);

                if (attrs['required'] && isEmpty(val)) {
                    element.parent().parent().addClass('has-error')
                } else {
                    element.parent().parent().removeClass('has-error')
                }
            });


            $timeout(function() {
                element.select2();
                element.select2Initialized = true;
            }, 100);

            var refreshSelect = function() {
                if (!element.select2Initialized) return;
                $timeout(function() {
                    element.trigger('change');
                });
            };

            var recreateSelect = function() {
                if (!element.select2Initialized) return;
                $timeout(function() {
                    element.select2();
                });
            };

            scope.$watch(attrs.ngModel, refreshSelect);

            if (attrs.ngOptions) {
                var list = attrs.ngOptions.match(/ in ([^ ]*)/)[1];
                // watch for option list change
                scope.$watch(list, recreateSelect);
            }

            if (attrs.ngDisabled) {
                scope.$watch(attrs.ngDisabled, refreshSelect);
            }
        }
    };
})