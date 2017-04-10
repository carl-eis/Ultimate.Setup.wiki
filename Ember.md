### Install Ember

	$ npm install -g yarn
    $ yarn global add ember-cli


### Additional steps for windows users

The Ember command line has historically never performed well on windows, but this has been made a little more bearable by Windows 10 support for SymLinks.

First, clone your project (in administrative powershell) and switch to your project root folder.
Then, run the following commands:

    $ Set-ExecutionPolicy Unrestricted -scope Process
    $ npm install --save-dev ember-cli-windows-addon
    $ ember windows

If you have some trouble getting this to work (you shouldn't!) then more information [can be found at the official repo.](https://github.com/felixrieseberg/ember-cli-windows-addon)

### Ember Setup

Ready to create a new Ember application?

First, switch to your working directory: 

    $ cd ~

Next, create an application with the ember cli:

    $ ember new myApplicationName
    $ cd myApplicationName

While you get started with your new Ember app, you'll want to install these:
- Boostrap
- SCSS

Enter this:

    $ ember install ember-cli-sass && ember install ember-cli-bootstrap-sassy && echo '@import "bootstrap";' > ./app/styles/app.scss && rm ./app/styles/app.css

Next, create some basic routes

    $ ember g route index && ember g route about-us && ember g template partials/navbar && sed -i "1i\{{partial 'partials/navbar'}}" app/templates/application.hbs