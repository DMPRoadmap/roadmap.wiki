To perform upgrade & data migration from DMPonline_v4, please follow these steps:

First of all, make copies of your instance's configuration files, especially `config/branding.yml` and `config/initializers/devise.rb` and make sure these are present during all `db:migration` steps.

1. `git fetch`
2. `git checkout v0.1.9_old_schema`

    ```ruby
    rake db:migrate
    rake migrate:seed
    rake migrate:permissions
    ```

3. `git checkout v0.2.0_transitional_schema`

    ```ruby
    rake db:migrate
    ```

4. `git checkout v0.2.1_new_schema`

    ```ruby
    rake db:migrate
    ```