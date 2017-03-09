To perform upgrade & data migration from DMPonline_v4, please follow these steps:

First of all, make copies of your instance's configuration files, especially `config/branding.yml` and `config/initializers/devise.rb` and make sure these are present during all `db:migrate` steps.

It may be necessary for you to comment out either the `pg` or `mysql2` gems from within the Gemfile depending on which database you use for each of the steps below. 

The db/schema.rb or Gemfile.lock files may change during each step of the migration process. You should run `git stash` after running each section's migration steps. This will allow you to move on to the next step.

If you have multiple database instances defined, you may want to specify the environment in the rake commands below. (e.g. rake db:migrate RAILS_ENV=development)

**It is also highly recommended that you make a backup of your existing database prior to performing this migration!**

1. `git fetch --all`

   `git checkout v0.1.9_old_schema`

   `bundle install`

    ```ruby
    rake db:migrate
    rake migrate:seed
    rake migrate:permissions
    rake migrate:fix_languages
    ```

  `git stash`

2. `git checkout v0.2.0_transitional_schema`

    ```ruby
    rake db:migrate
    ```

   `git stash`

    _Be aware that this step may take a long time, depending on how many records you have._

3. `git checkout v0.2.1_new_schema`

    ```ruby
    rake db:migrate
    ```

   `git stash`

5. [Optional] You can always upgrade to the latest development version by running:

  `git checkout development`

    ```ruby
    rake db:migrate
    ```