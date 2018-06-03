The `static` module is a very simple form of _Content module_. It will load `html` content from the `content` folder into the html element with the id [[contentArea]]. 

    {"label": "Home", "type": "static", "args": "home.html"},

Whilst these content files usually have the `.html` extension, they are not in and of themselves full html documents. They only need to define the html elements that will appear inside the _contentArea_.

# Example
`content/home.html`

     <h1>Example Home Page Content</h1>
     <p>This is a paragraph in the example home page content.</p>
     <p>This is another paragraph.</p>

[[Back to Modules page|Modules]]