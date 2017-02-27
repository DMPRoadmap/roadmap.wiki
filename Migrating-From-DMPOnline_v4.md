To perform upgrade & data migration from DMPOnline_v4, please follow these steps:

* `git fetch`
* `git checkout v0.1.9_old_schema`

    ```ruby
    rake db:migrate
    rake migrate:seed
    rake migrate:permissions
    ```

* `git checkout v0.2.0_transitional_schema`
* `rake db:migrate`
* `git checkout v0.2.1_final_schema`
* `rake db:migrate`
