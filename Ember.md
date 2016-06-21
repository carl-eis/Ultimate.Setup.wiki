###Install Ember

    $ sudo npm install -g ember-cli

###Ember Setup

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