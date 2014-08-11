You can set the page title manually by passing a string in the breadcrumbSetPageTitle() function in your controller's action.

      public function index() {
         breadcrumbSetPageTitle("Welcome!");
      }

<b>Note:</b> Using the breadcrumbSetPageTitle() function will bypass the contentForPageTitle() check and the pageTitlePrefix() setting.

***

# IMPORTANT
As of Breadcrumb 2.1 - **_setBreadcrumbPageTitle_** function is now deprecated.