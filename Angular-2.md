# Angular 2
Angular 2 is a fully-fledged javascript framework, simliar to Ember. Angular 2 is developed and mantained
by Google, so it naturally has a lot of developer activity and packages to use. (Very popular!)

These are some basic instructions to get up and running with Angular 2.

--------------------

### 1. Angular Command Line

Thankfully, Angular 2 has a command line similar to that of Ember's. To install it, use

    $ yarn global add @angular/cli

Or alternatively, if you don't use yarn (YOU SHOULD!)

    $ npm install -g @angular/cli

### 2. Configuration

By default, Angular Cli uses npm. We will change this, because yarn is a lot faster.

    $ ng set --global packageManager=yarn

### 3. Starting a project

To create a new project, simply run the following:

    $ ng new PROJECT_NAME
    $ cd PROJECT_NAME
    $ ng serve

### 4. Adding SCSS

SCSS is an improved version of CSS. It is not included in Angular 2 by default, you will have to switch it on. Let's add Bootstrap-sass and switch on scss.

    $ yarn add bootstrap-sass
    $ yarn add node-sass
    $ ng set defaults.styleExt scss

We also need to move our main styles file. Let's put it inside a folder.

    $ mkdir src/styles/
    $ mv ./src/styles.css ./src/styles/main.scss

Now, open up your `.angular-cli.json` and make the following change in the styles section:

```
  "apps": [
    {
      ...
      "styles": [
        "styles.css" -> "./styles/main.scss"
      ],
      ...
    }
  ],
```

All set! you should be up and running with scss.

[Other commands are available here.](https://github.com/angular/angular-cli#usage)