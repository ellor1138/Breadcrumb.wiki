To manually build a breadcrumb trail navigation, simply pass an array of struct in your controller's action.

      public function index() {
         var loc = [];

         loc[1] = {text="Projects", controller="project", action="index"};
         loc[2] = {text="Type", controller="project", action="type"};
         loc[3] = {text="Web", controller="project", action="type", key=1};
         loc[4] = {text="Wheels"};

         createBreadcrumbAndTitle(loc);
      }

The plugin will render a breadcrumb trail navigation like this:

<a href="">Projects</a> / <a href="">Type</a> / <a href="">Web</a> / Web

If you use the breadcrumbPrefix() feature, the same code will render a breadcrumb trail navigation like this:

<a href="">Home</a> / <a href="">Projects</a> / <a href="">Type</a> / <a href="">Web</a> / Web

<hr>
Next: [Options](../wiki/Breadcrumb:-Options)