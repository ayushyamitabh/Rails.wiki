## Code Quality
We currently use two linters that run on this project [eslint](https://eslint.org/) for your js files and [stylelint](https://github.com/stylelint/stylelint) for your css files

For eslint we use the Airbnb config which enforces your code to conform to their [styleguide](https://github.com/airbnb/javascript) however we do have some modifications.
One of which is disabling warnings over using PureFunctions over PureComponents 

To make development easier please install an eslint and stylelint extension into the editor of your choice

## Components
We prefer to use `PureComponent`'s instead of normal `Component`'s.

## Creating Components and Exports
All Frontend components live within the `/website` folder
We utilize the following folder structure to organize the frontend folders of our project
```
src-|
    |- components
        |- Component1
             |- Component1.jsx
             |- Component1.test.jsx
             |- Component1.css
        |- Component2
             |- Component2.jsx
             |- Component2.test.jsx
             |- Component2.css
        |- index.js

    |- hoc
        |- hoc1
             |- View1.jsx
        |- index.js

    |- views
        |- View1
             |- View1.jsx
             |- View1.test.jsx
             |- View1.css
        |- View2
             |- View2.jsx
             |- View2.test.jsx
             |- View2.css
        |- index.js

    |- utils
    |- base-files
```
The index.js in each subdirectory imports all the components that belong to that directory and exports them.

## Importing Files and Components
**DO:**  import multiple components from their base directory eg. `import { Component1, Component2 } from '../components';`

**DO:**  If importing multiple components it is OK to place them on seperate lines
 eg. 
```
import { 
Component1,
Component2
 } from '../components';
```

**Don't** import components from their folder eg. `import { Component1 } from '../components/Component1';`

**Don't** have several imports to get multiple components from the same source eg.
 ```
import { Component1 } from '../components';
import { Component2 } from '../components';
```

## Tests
You should write tests for every component or view your create at the bare minimum you should write snapshot tests. Refer to the testing doc

## ProtectedRoutes
We use ReactRouter v4 for this project so naturally for routes we use the `<Route/>` Component
But there are instances in which we need to create `ProtectedRoutes` we have an HOC called `WithProtectedView` You can wrap this around your view and your view will only be accessible if the user is authenticated.
There are 2 HOC's in this project
