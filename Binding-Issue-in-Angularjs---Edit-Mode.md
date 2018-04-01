Hello

I am using select-2 in on of my Angular JS project by using below directive and the latest version of Select-2

It works fine when I load the empty form and when the user selects the input, whereas, when I am trying to open this form in edit mode, we found out that sometimes binding does not work.

**Cause:**

I observed that issue only occurs when listing data [ng-options] comes after ng-model data, in this case, select-2 actually recreates the dropdown by destroying the existing object.

I tried to save ngModel data before recreation but I don't understand how it becomes undefined before.

It works smoothly if listing data comes before ng-model