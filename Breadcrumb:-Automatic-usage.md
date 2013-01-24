In the init block of your controllers, simply add the filters() function.

      public void function init() {
         filters(through="createBreadcrumbAndTitle");
      }

<b>Tips:</b> You could also put the filters() function in the init block of Controller.cfc and use the super.init() call in your other controllers.

<hr>

Next: [Manual usage](../wiki/Breadcrumb:-Manual-usage)