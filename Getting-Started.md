#Getting Started

##Setting up EVOKE ON RAILS Locally

###Install Rails
If you do not already have Rails installed you'll need to go through the appropriate steps to get Rails 5.0.0 up and running on your machine using ruby 2.2.2 (the same as EVOKE ON RAILS production servers).
[Here is a good place to find the right tutorial for you.](http://railsapps.github.io/installing-rails.html)

###Install PostgreSQL
Make sure you have an updated PostgreSQL installed. Open a terminal and run `psql --version`. If you see a version number greater than 9 you're good to go! If you see a version number, but it's less than 9 or you don't see any version number at all [follow these steps for your operating system](https://wiki.postgresql.org/wiki/Detailed_installation_guides) to get an up to date version.

###Clone the Repository
Now you're ready to clone the EVOKE ON RAILS repository onto your local machine. First, using the terminal, go into the directory you want to work from (if you don't already have a work directory set up I recommend creating a `code/` directory at the root directory to house all your different projects). Make sure you have your relevant SSH keys on GitHub. Now run `git clone git@github.com/Evoke/evoke_on_rails.git`. That's it! You now have all the EVOKE ON RAILS code on your machine!

###Get the Keys!
There are a few API keys you'll need to ensure that everything works as it should. In the root directory make a file called `.env` and fill it with the keys. Contact one of the repo managers for the contents of those files.

###Installing EVOKE ON RAILS
Just a few steps left, promise!

With the repository cloned, go into the directory and run `bundle install` to make sure all necessary gems are installed onto your system.

Then, go into the `config/database.yml` file and change the settings under  `development:` and `test:` to match the credentials you set up when you installed PostgreSQL.

> Useful PostgreSQL Commands
> `psql`
>   * `\du` - list all users
>   * `\l` - list all existing databases

Now you can create the local database on your machine by running `rake db:create && rake db:migrate`. This will simultaneously create the database and create all the tables and columns needed.

To seed the database with dummy data, run `rake db:seed dummy=true`.

Run the `rails s` command to make sure everything installed properly. If the server starts up fine and is available at `localhost:3000` then you did it! EVOKE ON RAILS is successfully installed. If you go to `localhost:3000/home`, you can bypass the splash page.

### Image Upload
Paperclip (a image upload gem) needs a hand from image magick so we can see what has been uploaded. To support it, run those commands (unix/linux)
> `sudo apt-get update`

> `sudo apt-get install imagemagick`

### Assets Compilation
**Common Issue:** _Asset was not declared to be precompiled in production_
Add `Rails.application.config.assets.precompile += %w( _FILENAME_.css )` to `config/initializers/assets.rb` and restart your server

###Get Coding!
Like seriously...What are you waiting for?
