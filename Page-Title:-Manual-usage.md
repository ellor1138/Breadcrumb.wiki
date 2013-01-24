You can set the page title manually by passing a string in the setBreadcrumbPageTitle() function in your controller's action.

      public function index() {
         setBreadcrumbPageTitle("Welcome!");
      }

<b>Note:</b> Using the setBreadcrumbPageTitle() function will bypass the contentForPageTitle() check and the pageTitlePrefix() setting.