To perform upgrade & data migration from DMPonline_v4, please follow these steps:

First of all, make copies of your instance's configuration files, especially `config/branding.yml` and `config/initializers/devise.rb` and make sure these are present during all `db:migrate` steps.

It may be necessary for you to comment out either the `pg` or `mysql2` gems from within the Gemfile depending on which database you use for each of the steps below. You may also need to run bundle install prior to executing each of the steps.

The db/schema.rb or Gemfile.lock files may change during each step of the migration process. You should run `git stash` after running each section's migration steps. This will allow you to move on to the next step.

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