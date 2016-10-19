## Adding generated CSS code to the document
You can add any CSS code from a string to the document using the function ```myoui.css_utils.add_css```.
E.G:
```coffee-script
code = '''
.MySelector {
    height: 100px;
    width: 500px;
    background-color: blue;
}
'''
# Adding css code to the document
myoui.css_utils.add_css code
```

## Generating CSS font faces
You can use ```myoui.css_utils.font_face``` to generate font faces and attach local font files to the document using this simple code.

```coffee-script
{css_utils} = require 'myoui'

# font_face parameters : (family, local_name, weight, style, font_uri) 
code = css_utils.font_face 'Roboto', 'Roboto Light', 300, 'normal', require './path/to/the/font/Roboto-Light.woff'
# Requiring the font file will force the copying of the file if you are using webpack.

# Adding css code to the document.
css_utils.add_css css_code

```


## Adding CSS files to the document
This is an example which shows how to read CSS files and append the code to the document using ```myoui.css_utils.add_css``` ensuring the css file will be copied by webpack and allowing compatibility with electron.

```coffee-script
{css_utils} = require 'myoui'

if process.browser # browser code
    css_code = require 'raw!./css/fonts_and_animations.css'
else # electron code
    fs = require 'fs'
    dirname =  __dirname.replace(/\\/g, '/')
    css_code = fs.readFileSync dirname + '/css/fonts_and_animations.css', 'utf8'

# Adding css code to the document
css_utils.add_css css_code
```

Where the css file will be required depending if your app is being executed
in electron or in a browser (using webpack).

