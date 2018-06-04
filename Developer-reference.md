# List of current generic classes

* [[Enclosure classes]]
* [[Pattern classes]]
* [[Button classes]]
* [[Box shadow classes]]
* [[Menu classes]]

## Enclosure classes
These classes are used to define background, font, text shadow and border colours of an element and can be applied to elements such as headers, sidebars footers or document body. 

When combined with HTML tag, eg. '.enclosure1 h1{}', they can also give specific styles to these tags.

## Pattern classes
Patterns can be applied to any element with a background in order to overwrite its styles with gradients, textures, images etc. 

## Button classes

Button classes can be used with any element that acts like a button and do not have to be restricted to button HTML tags.

## Box Shadow classes

We decided to separate box shadow styles from enclosures so that theme creators can choose not to use them and still be able to apply pallets without conflicts. They can be applied to any element that needs to stand out and be more defined against its background.

## Menu classes

These classes allow the theme creator to individually style navigational elements as well as lists containing multiple links taking the user offsite, such as a social menu.

# The main template 
### template.html
Your html template will be used to replace the the contents of the html `body` tag on the page. Various reserved BlockPress `id` values mark not just standard theme elements, but also where javascript can modify contents. These include:
* [[sitetitle]]
* [[tagline]]
* [[menuArea]]
* [[contentArea]]

# Module templates
## The Steem Module
The `steem` module contains several templates used for displaying post, comment and user profile data taken from the steem blockchain. Each of these has a set of special `id` and `class` values, in addition to curly braced place-holders that indicate where in the template various types of data can be inserted. A `theme` can have its own version of these files effective changing how the site will display.

* [[steem-profile.html]]
* [[steem-posts.html]]
* [[steem-post.html]]
* [[steem-comment.html]]

Back to [[Styling]], [[Modules]].