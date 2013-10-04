### Add title
You can add a title at the end of the breadcrumb trail navigation. Simply pass a string to the appendTitle params in you controller's action.

      public function index() {
         params.appendTitle = "Welcome!";
         createBreadcrumbAndTitle();
      }