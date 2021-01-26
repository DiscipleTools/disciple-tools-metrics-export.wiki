## Steps Involved in Creating a Custom Export

1. Extract the starter plugin folder from this repo.
1. Refactor the default names of classes and variables. 
1. Updated the SQL statement to get the data you want.

Done!

The Metrics Export Plugin has been developed with the idea that every group or organization might need different data exported beyond the default data that comes with the plugin. So a starter plugin with instructions is included with `@todo` notes in the code to help with your first extension.

---

## (1) Extract the starter plugin folder from this repo.

- The starter plugin is the folder called `plugin-extension-template` [found in the main plugin code folder](https://github.com/DiscipleTools/disciple-tools-metrics-export/tree/master/plugin-extension-template). 

- This plugin comes ready with default plugins registration and will work immediately on a Disciple.Tools system with the Metrics Export plugin installed. 

```
/**
 * Plugin Name: Plugin Extension Template
 * Plugin URI: https://github.com/your-name/your-repo
 * Description: The Plugin Extension Template is a quick start plugin for adding another export format to the Disciple Tools - Metrics Export.
 * Version:  0.1
 * Author URI: https://github.com/DiscipleTools
 * GitHub Plugin URI: https://github.com/DiscipleTools/disciple-tools-metrics-export
 * Requires at least: 4.7.0
 * (Requires 4.7+ because of the integration of the REST API at 4.7 and the security requirements of this milestone version.)
 * Tested up to: 5.6
 */
```

- Move this folder to the wp-plugins folder on your dev server or live server

- The plugin comes with: 
```

```

- Comes with two examples of creating a custom export: Simple and Advanced.

## (2) Refactor the default names of classes and variables.



## (3) Updated the SQL statement to get the data you want.



