A MyoUI instance contains classes to generate UI elements customized with a theme. If you don't define any theme on MyoUI instance creation, it will use the default theme.

A UI element instance is an object which contains a react component ```element.ui```

When you use the react component in your render function, you should pass as component properties the settings required by the element type.

You can consult here the [[data models reference|https://github.com/myou-engine/myoui/wiki/Data-models-reference]].

I will add more details in the future, but there is a simple example auto-explained about how to render a MyoUI element.

## Rendering a MyoUI button (complete example)
```coffee-script
{MyoUI, Theme, mixins, react_utils} = require 'myoui'

# adding default css code to the document:
require 'myoui/default_fonts'
require 'myoui/default_animations'

# Creating a myoui instance
myoui = new MyoUI

# Creating a button
btn = new myoui.Button

# Creating button data model
button_data_model = 
    label: 'Button example'
    icon: require './static_files/images/icon.png'
    onMouseUp: (event)-> alert 'Hi!'

# MyoUI includes some React utils.
{Component, React, ReactDOM} = react_utils
# "Component" returns a radium component which will allow us 
# to use arrays and objects combined in the same style property. 
# You can see more info here: https://github.com/FormidableLabs/radium

main_component = Component 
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
            btn.ui button_data_model

# Rendering main_component with ReactDOM in our HTML element ```app```
ReactDOM.render main_component(), document.getElementById('app')
```