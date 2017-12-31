A basic theme consists of just two files, `style.css` and `template.html` although as some content modules contain html templates of their own, each theme is given a chance to overwrite these also.

# Create your theme folder and core files.
First create your theme a folder in the `theme` directory. The name of this folder is effectively the name of your theme, and you will reference this folder name in the config file to tell the site which theme to load. If your theme has any embedded images it is customary to create an `img` folder inside the theme. You may create similar folders for other kinds of theme related resources.

## Create the template file.
All themes need a base template file. This has to be called `template.html` and it might be easiest to copy an example from one of the other themes. See the [[Full HTML template reference]] for further details.

## Create the css file.
The css file needs to be called `style.css`. You can start from scratch, but it might be easier to copy and modify an existing themes css file.

# Full HTML template reference
Your html template will be used to replace the the contents of the html `body` tag on the page. Various reserved blockpress `id` values mark not just standard theme elements, but also where javascript can modify contents. These include:
* [[sitetitle]]
* [[tagline]]
* [[menuArea]]
* [[contentArea]]




