# Workflow
Install GPG. For macOS you can either use the minimal version provided by Homebrew (`brew install gnupg`) or use the full-fledged GPG suite from https://gpgtools.org/.

Install python development dependencies.
```bash
pip install -r requirements/dev.txt
```

Install node dependencies.
```bash
npm install
```

Initial compilation of TypeScript and Sass. Also copies static npm files.
```bash
gulp build
```

Start watcher for recompiling TypeScript and Sass on changes.
```bash
gulp watch
```

Start django server.
```bash
python strassengezwitscher/manage.py runserver
# or
cd strassengezwitscher
python manage.py runserver
```

**Work work work**

Test your new code.
```bash
## Test Python code
# test with your default python version
python strassengezwitscher/manage.py test strassengezwitscher
# or
cd strassengezwitscher
python manage.py test

# test all supported python versions
tox


## Test Typescript code
gulp test:typescript


## Test End-to-End ( needs running server on port 8000 )
gulp test:e2e
```

Lint your new code.
```bash
gulp lint
```

Commit your changes.

# Project Structure
These are the most important files and directories:
```
Strassengezwitscher
├── frontend    // directory for Angular2.
│   ├── main.ts    // main file of Angular2 that is loaded. Include your apps here.
│   └── app
│        └── <app.component.(ts|html)>   // controller and templates of Angular2 main app component.
│        └── component   // directory for each component
│               └── <....component.(ts|html)>   // controller and templates of Angular2 main app component.
│               └── <index.ts>   // used as a barrel to rollup exports
├── gulpfile.js    // define your gulp tasks here.
├── package.json    // add your node dependencies here.
├── requirements.txt    // add your python dependencies here.
├── strassengezwitscher    // directory of django project.
│   └── <django apps>
├── tsconfig.json    // configuration for TypeScript translation.
├── typings    // directory of additional type information for TypeScript.
└── typings.json    // add your typing dependencies here.
```

# Angular
We use [Angular2](http://learnangular2.com) and write our code in TypeScript.

## Typings
With [typings](https://github.com/typings/typings) you can add TypeScript definitions for common JavaScript libraries. They are necessary to make your TypeScript code work with plain JavaScript libraries.

* To search for definitions: `typings search [lib]`
* To install and save to `typings.json`: `typings install [lib] --save`

The definitions in `typings.json` will be automatically installed after `npm install`.

## Templates in Angular2
In Angular2 you have the option to either use `template` or `templateUrl` the set the template of a component. Since templates tend to become more complex, we prefer the use of `templateUrl`. It's also better to have only one programming language in a file.
In order to improve the loading of resources on the client side, the template is automatically embedded in the TypeScript file.

## Barrels in Angular2
We make use of the [barrel](https://angular.io/docs/ts/latest/guide/style-guide.html#!#04-10) concept for components of our Angular2 application.
Hence adding a new component, requires an index.ts in its directory, which serves as a barrel.
Furthermore the new component has to be added in the systemjs.config.js in `appBarrels = [ ..., 'app/newComponent',]` and in the gulp.config.js in the `systemjs_config { packages: {'app/newComponent': { main: 'index.js'}, ...}`

# Django
We use Django 1.9.

## Don't be afraid of apps
In order to get a better understanding of Django apps, you should have a look at this [video](https://www.youtube.com/watch?v=A-S0tqpPga4):

To summarize it:
- An app is a unit of reuse.
- It should be possible to describe the functionality of an app in 1-2 short sentences.

For example, we have the following apps:
- **mapobjects**: Handles approving user generated objects for the map
- **map**: Graphical representation of map objects
- **facebook**: Responsible for the connection to Facebook including like statistics, ...
- **events**: Handles all events happening in real life

## Connecting Django and Angular
It is still necessary to create a page in Django that provides the tag of your Angular component. See `index.html` of the map app in the Django project.