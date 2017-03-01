To perform upgrade & data migration from DMPOnline_v4, please follow these steps:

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