## Requirements
Roadmap is a Ruby on Rails application that requires the following: 
* Ruby >= 2.0.0p247
* Rails >= 4.0
* MySql >= 5.0 OR Postgres >= ?

Further details on how to install Ruby on Rails applications are available from the Ruby on Rails site: http://rubyonrails.org

Further details on how to install MySQL and create your first user and database. Be sure to follow the instructions for your particular environment. 
* Install: http://dev.mysql.com/downloads/mysql/
* Create a user: http://dev.mysql.com/doc/refman/5.7/en/create-user.html
* Create the database: http://dev.mysql.com/doc/refman/5.7/en/creating-database.html

You may also find the following resources useful:
* The Getting Started Guide: http://guides.rubyonrails.org/getting_started.html
* Ruby on Rails Tutorial Book: http://www.railstutorial.org/

## Installation
* Create your database 
  * For MySQL: Select UTF-8 Unicode (utf8) encoding.
* Fork the repository and then clone it onto your server

>     > git clone https://github.com/[your organization]/roadmap.git

>     > cd roadmap

* Make copies of the yaml configuration files and update the values for your installation

>     > cp config/database_example.yml config/database.yml
>     > cp config/secrets_example.yml config/secrets.yml

* Make copies of the example gem initializer files and update the values for your installation

>     > cp config/initializers/devise.rb.example config/initializers/devise.rb
>     > cp config/initializers/recaptcha.rb.example config/initializers/recaptcha.rb
>     > cp config/initializers/wicked_pdf.rb.example config/initializers/wicked_pdf.rb
>     > cp config/locales/*.static.yml.example config/locales/*.static.yml

* Create an environment variable for your instance's secret (as defined in config/secrets.yml). You should use the following command to generate secrets for each of your environments, storing the production one in the environment variable:

>     > rake secret

* Run bundler and perform the DB migrations

>     > gem install bundler (if bundler is not yet installed)

>     > bundle install

>     > rake db:schema:load

>     > rake db:seed    (Unless you are migrating data from an old DMPOnline system)

* Start the application

>     > rails server

* Verify that the site is running properly by going to http://localhost:3000
* Login as the default administrator: 'super_admin@example.com' - 'password123'

## Post Installation
You should perform the following tasks prior to deploying the system on a server that is accessible to the web.

* Delete the users included in the seeds.rb file (e.g. super_admin@example.com) or at least change their passwords.
* Make sure you have created unique secrets for your config/secrets.yml file (see instructions above)
* Update the site's [Branding](https://github.com/DMPRoadmap/roadmap/wiki/branding)
* Update the mailer url in config/environments/production.rb line 68