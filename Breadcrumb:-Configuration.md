> All the plugin settings should be place in the config/settings.cfm files of your ColdFusion on Wheels application.

### Breadcrumb trail navigation activation
To activate/deactivate the breadcrumb trail navigation. (Default: true)

    set(contentForBreadcrumb=boolean);

### Breadcrumb prefix
To add a prefix to the breadcrumb trail navigation. (Default: false)

    set(breadcrumbPrefix=boolean);

### Breadcrumb prefix text
The string to be used for the breadcrumb prefix. (Default: "Home")

    set(breadcrumbPrefixText="string");

### Breadcrumb prefix link
The link to be used for the breadcrumb prefix. (Default: {route="home"})

    set(breadcrumbPrefixLink="{route=' ', controller=' ', action=' '}");

### Breadcrumb prefix class
The string to be used for the breadcrumb prefix class. (Default: "home")

    set(breadcrumbPrefixClass="string");

### Breadcrumb class
The class to be append to the &lt;ul&gt; tag of the breadcrumb trail navigation. (Default: "breadcrumb")

    set(breadcrumbClass="string");

### Breadcrumb active class
The class to be append to the &lt;li&gt; tag of the active element of the breadcrumb trail navigation. (Default: "active")

    set(breadcrumbActiveClass="string");

### Breadcrumb hierarchy separator
The separator to be used with the breadcrumb trail navigation. (Default: "&lt;span class='divider'&gt;/&lt;/span&gt;")

    set(breadcrumbSeparator="string");

### Breadcrumb black list
You can set a black list of terms the plugin should remove from the breadcrumb navigation list. (Default: "")

    set(breadcrumbBlackList="string,string,string");

### Hide key
You can hide the key from the breadcrumb trail navigation. (Default: false)

    set(breadcrumbHideKey=boolean);

### Label
You can set a "label" to appear before the breadcrumb. (Default: false)

    set(breadcrumbLabel=boolean);

### Label text
This the configuration to set the text (label) to appear before the breadcrumb. (Default: "You are here: ")

    set(breadcrumbLabelText="string");

### Label class
This is the configuration to set the label class. (Default: "breadcrumb-label")

    set(breadcrumbLabelClass="string");

<hr>
Next: [Automatic usage](../wiki/Breadcrumb:-Automatic-usage)