### Add title
You can add a title at the end of the breadcrumb trail navigation. Simply pass a string to the appendTitle params in you controller's action.

      public function index() {
         params.appendTitle = "Welcome!";
         createBreadcrumbAndTitle();
      }

###Hyphen separator
Since Wheels converts camelCase controllers to lowercase strings with hyphens as word delimiters in the address bar. You can separate the camelCase controllers to create two separate links. This option only work with 2 words camelCase controller i.e., "editUser" or "viewInfo". Complex camelCase controller i.e., "editUserInfo", "viewInfoByCategory" won't be convert in separate links.

      --- adminProject.cfc ---

      public function edit() {
         params.separateHyphens = true;
         createBreadcrumbAndTitle();
      }

<img src="https://github.com/ellor1138/Breadcrumb/blob/master/src/images/breadcrumbHyphenCheck.png?raw=true" style="padding:10px; border:1px solid ##c4c4c4;">