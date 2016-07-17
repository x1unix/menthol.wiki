# Starter pack

If you're just getting started, you can clone or [download](https://github.com/odin3/kratos/archive/master.zip) the repo. Inside this repo you can find **Starter Kit**. The starter kit includes configured environment for development for the browser, as well as a collection of usage examples to help you get started.

***
**Attention!** - In this example we will use **NodeJS**, so if you don't have it - [download it from here](http://nodejs.org).
Also we recommend to use [Visual Studio Code](https://code.visualstudio.com) as text editor, we will use it in this tutorial but you can use any another.
***


### Prepare environment
Unzip downloaded folder with Kratos and go to **demo** folder and open it in **Visual Studio Code**. This folder contains our starter kit with all materials for tutorial.

Open terminal in **VS Code** using `CTRL + ~` or `View > Integrated terminal` and type there:
```bash
npm install
```
This will install build utilities, typescript necessary modules.


### Creating an app
Create a new file **index.html** with simple HTML markup:
```html
<!doctype HTML>
<html>
  <head>
    <meta charset="UTF-8">
  </head>
  <body>
    <div id="app"></div>
    <script src="app.js"></script>
  </body>
</html>
```

In this document we have a div with id **app** where our app will be located and imported file **app.js** with our logic for the app.

Now we have to create script file where we will use Kratos to show elements on page.
In this example we will use **TypeScript** and will transpile it to plain JavaScript.
Lets create file **app.ts** with this contents:
```typescript
// In this example we use local libraries from starter kit.
// If you're using npm, import from 'kratos/ui'

import {Form} from '../ui';
import {Button} from '../components';

// Create main app frame
var app = new Form( document.getElementById('app'), function() {
  // Set height and width to full screen in bootstrap function
  this.height = Math.max(document.documentElement.clientHeight, window.innerHeight || 0);
  this.width = Math.max(document.documentElement.clientWidth, window.innerWidth || 0);
  console.log('Application loaded');
});

// Create simple button
var simpleButton = new Button(app);

// Set position in pixels
simpleButton.top = 32;
simpleButton.left = 32;

// Font size must be set in pixels
simpleButton.font.size = 16;

// Set text for button
simpleButton.text = "Click on me!";

// Set text color
simpleButton.foreColor = "#ff0000;

// Add some event listener on click
simpleButton.on('click', function() {
  this.text = 'Hello World!!!!';
  this.top = 86;
});

// Append button to parent element (in our case its app)
app.controls.add(simpleButton);
```

Now it's time to build our application. In this example we use **Gulp** with prepared config. To run it you can use prepared task configuration for VSCode in file **tasks.json** or open Terminal and type:
```bash
gulp make
```
You will see generated **app.js** file and now you can open **index.html** in your browser and see the result.

### Using Kratos with bower or npm
You can use Kratos with package managers like npm, just type `npm install kratos` and import it in your script.

### Next steps
Check out **Tutorial** section in Wiki or see examples in Starter pack to learn more.







