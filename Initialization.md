
## Initializing MyoUI with the default theme.
```coffee-script
{MyoUI, Theme, mixins, css_utils, react_utils} = require 'myoui'

# adding default css code to the document (optional)
require 'myoui/default_fonts'
require 'myoui/default_animations'

# Creating a MyoUI instance with the default theme
ui = new MyoUI
```

## Initializing MyoUI using the custom theme.
```coffee-script
{MyoUI, Theme, mixins, css_utils, react_utils} = require 'myoui'

# adding default css code to the document (optional)
require 'myoui/default_fonts'
require 'myoui/default_animations'

# Creating custom theme extending the default theme.
class CustomTheme extends Theme
    constructor: ->
        # Modifying a default property
        @colors.light = '#eaeaea'

        # Extending the theme
        @my_custom_property = '24px'
            
# Creating a myoui instance using our custom theme instance
ui = new MyoUI new CustomTheme
```