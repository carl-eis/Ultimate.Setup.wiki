Installing Ruby on Windows
===========================

# 1. [Download Ruby](http://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-2.2.5.exe)

For more information, check out the writeup at http://rubyinstaller.org/downloads/ - I've pre-selected the most applicable version of ruby for your convenience.

-----------

# 2. SASS (IF you are a web dev)

### 1. Install the latest HAML/SASS gem

When I discovered this technique, the latest gem was installed as follows:

	gem install haml-edge

However, in the meantime there have been beta releases of SASS 3.0, which should achieve the same ends. install this gem as follows:

	gem install haml --pre

If you’re curious if anything more recent has been released, check out the HAML/SASS blog.

### 2. Setup your local project directory

Do this however you like: I usually start with an index.html and fresh directories for stylesheets, images, and javascript. Populate with any templates/frameworks you may have, as desired. Just make sure you have a directory for you SASS files in place. Here is an absolute bare-bones version to show how this technique applies:


### 3. Summon the sass --watch kraken

Finally, from the command line, run this line to make the magic happen:

	sass --watch path_to_sass:path_to_css

The path before the colon is wherever your SASS files are located… the path after the colon is where you want the CSS to be generated. Of course, your HTML should reference the location of the CSS files. Keep in mind: when styling this way, any changes you make to a CSS file will be lost if/when the SASS file is changed (the overwrite is automatic).

Also note that you will need to run this step each time you want to enable auto-compiling SASS. It will run in the background, and instantly take action if a SASS file has been changed:


And that’s it. Whenever you make changes to any SASS files in the directory you specified, the corresponding CSS files will be automatically updated (and created, if necessary). This lets you benefit from the dynamic nature of SASS without requiring any framework setup.