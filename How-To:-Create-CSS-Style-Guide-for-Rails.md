###Benefits of CSS style guides
- Styleguide provides list of available components in all variations.
- Styleguide helps you name components (and their elements) better, because of lack of project context.
- Styleguide lets you check how components looks like without the need to visit project pages.
- Styleguide helps you write isolated components that are reusable across pages (and projects). 
- Components can by written without opening a project, developing component can be done in the Styleguide itself.

###Impact on coding habits
Having Styleguide push programmer to write components in reusable way. Mistakes in structure or naming can be spotted easily, while trying to reuse component in Styleguide. Trying to use component in different wrappers or with different child components helps programmer write reusable code.

### Rails Integration
There are many CSS Styleguide tools, but we found [LivingStyleGuide](https://github.com/livingstyleguide/livingstyleguide) the most convinient to use with Rails.

Add this line to Gemfile:
```
gem 'livingstyleguide'
```

Add `styleguide.html.lsg` to stylesheets folder with a basic configuration:
```
#
# CSS Style guides
#
# visit on localhost:
# http://localhost:3000/assets/styleguide.html
#

source: 'application.scss'
footer: ''
header: ''
javascript-after:
  - 'application.js'
```

To add styleguide for particular component, add markdown file with exactly same name as corresponding component (for example: `_filepicker.md`). Files will be discovered by scanning `application.scss` for `@import`, thus wildcard scss @importing can not be used.

Example of `_filepicker.md`:

        # Filepickers
        
        ~~~
        <div class="filepicker">
            <div class="filepicker-content">
                <span class="info">Upload file from your computer</span>
                <label class="btn-filepicker" for="fp1">Choose a file</label>
                <input type="file" name="document[file]" id="fp1">
            </div>
        </div>
        ~~~

#### Custom Styleguide Styling

To customise stylegude page additional css can be injected via `styleguide.html.lsg` file. Our config file:

```
#
# CSS Style guides
#
# visit on localhost:
# http://localhost:3000/assets/backend/styleguide.html
#

source: 'application.scss'
footer: ''
header: ''
javascript-after:
  - '../application.js'

styleguide-scss: |
    body {
        background-color: #f6f4f4;
    }

    .livingstyleguide--headline,
    .livingstyleguide--sub-sub-headline {
        width: 730px;
        font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
    }

    .livingstyleguide--headline {
        margin-top: 80px;
        font-size: 50px;
    }

    .livingstyleguide--paragraph {
        display: block;
        padding: 20px;
        border: 1px solid #ccc;
        border-radius: 4px;
        background-color: #fff;
        width: 730px;
        margin-bottom: 0;
        font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
    }

    .livingstyleguide--paragraph + .livingstyleguide--example {
        border-top-color: #F1F1F1;
        border-top-left-radius: 0;
        border-top-right-radius: 0;
        margin-top: -3px;
    }

    .livingstyleguide--example {
        position: relative;
        overflow: initial;
        padding: 40px 20px 20px 20px;
        border: 1px solid #ccc;
        border-bottom: none;
        border-top-left-radius: 4px;
        border-top-right-radius: 4px;
        background-color: #fff;
        width: 730px;
    }

    .livingstyleguide--example:before {
        display: block;
        content: "example";
        position: absolute;
        top: 0;
        left: 0;
        color: white;
        background-color: #ccc;
        padding: 4px;
        border-bottom-right-radius: 4px;
        font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
    }

    .livingstyleguide--example:after {
        display: block;
        content: "code";
        position: absolute;
        bottom: -24px;
        left: 0;
        color: white;
        background-color: #ccc;
        padding: 4px;
        border-bottom-right-radius: 4px;
        font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
    }

    .livingstyleguide--code-block {
        padding: 30px 20px 20px 20px;
        border: 1px solid #ccc;
        border-top-color: #F1F1F1;
        border-bottom-left-radius: 4px;
        border-bottom-right-radius: 4px;
        background-color: #F9F9F9;
        width: 730px;
        overflow: auto;
    }

    .livingstyleguide--code-span {
        background-color: #EFEFEF;
        padding: 3px;
    }

    pre code {
        color: #bd4147 !important;
    }
```
