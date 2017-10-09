A MyoUI instance contains classes to generate UI elements customized with a theme. If you don't define any theme on MyoUI instance creation, it will use the default theme.

A UI element instance is an object which contains a react component ```element.ui```

When you use the react component in your render function, you should pass as component properties the settings required by the element type.

You can consult here the [[data models reference]].

I will add more details in the future, but there is a simple example auto-explained about how to render a MyoUI element.

## Rendering a MyoUI button (complete example)
```coffee-script
{MyoUI, Theme, mixins, react_utils} = require 'myoui'

# adding default css code to the document:
require 'myoui/default_fonts'
require 'myoui/default_animations'

# Creating a myoui instance
myoui = new MyoUI

# Creating button data model
button_data_model = 
    label: 'Button example'
    icon: require './static_files/images/icon.png'
    onMouseUp: (event)-> alert 'Hi!'

# MyoUI includes some React utils.
{React, ReactDOM} = react_utils

class MainComponent extends React.Component 
    render: ->
        # It will MyoUI button inside of a div.
        React.DOM.div
            className: 'ButtonExample'
            style:
                # Here we are using properties from the theme
                backgroundColor: myoui.theme.colors.dark
                width: '100vw'
                height: '100vh'
            # btn component using button_data_model as properties.
            React.createElement myoui.Button, button_data_model

# Rendering MainComponent with ReactDOM in our HTML element ```app```
ReactDOM.render React.createElement(MainComponent), document.getElementById('app')
```