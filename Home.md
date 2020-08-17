## Overview
The opencart system follows the MVC (Model, View, Controller) pattern. The view files determine the layout and some of the styling of the opencart pages, while a set of PHP controllers generate the content to be displayed in the views. The model contains PHP data objects that represent database entities the application uses.

Modifying an opencart interface is a little more tricky than with an ASP.NET MVC application, though, because:
* The layout and appearance aren't actually determined by the files in the /views folder, but instead largely by the files within /templates. The latter is also where we find the CSS files that need to be modified.
* Most users will need to modify the layout and appearance of an opencart store through the admin dashboard, and this limits modifications to what the installed modules allow. Arbritrary code cannot be inserted or modified easily.

In order to change the site's content or add funtionality, we must develop a module to be installed through the opencart dashboard - i.e. insert a controller, view and template file.