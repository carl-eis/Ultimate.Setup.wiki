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

[Other commands are available here.](https://github.com/angular/angular-cli#usage)