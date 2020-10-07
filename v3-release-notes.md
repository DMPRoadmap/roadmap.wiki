### _Draft_


## Developer Notes

* _Rails 5_ - This release includes an upgrade to Rails 5.2, Ruby 2.6.3, Node 10.x+ and Yarn 1.22+
* _Credentials_ - The application's sensitive credentials have moved from the various YAML files and initializers ito Rails' new [encrypted credentials system](https://medium.com/cedarcode/rails-5-2-credentials-9b3324851336).
  * Run `EDITOR=vi rails credentials:edit` (Note: you can use editors other than vi) and copy the content of the `config/credentials.yml.example`.
  * Update any custom code you have that references those old values (e.g. `Rails.application.credentials.devise[:secret_key]`)
* _Configuration_ - All custom configuration has been moved from `config/application.rb`, `config/branding.yml` and various `config/initializers/*.rb` into a single `config/initializers/_dmproadmap.rb` file. This was done to consolidate the applications configuration and make it easier for installations to manage their config.
  * You will need to evaluate your existing configuration and update this new file accordingly.
  * You will also need to evaluate any custom code you may have to use these new files. For example: `Rails.configuration.branding[:organisation][:name]` becomes `Rails.configuration.x.organisation[:name]`
* **Warning -- check your customized code!** If you have placed any customizations to the base DMPRoadmap code in the `lib/` directory, you will need to move them into the `app/` directory. Rails 5+ has [disabled the autoload feature](https://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html#autoloading-is-disabled-after-booting-in-the-production-environment) in the production environment. You will need to move your code into the `app/` directory and update the module/class hierarchies accordingly (e.g. `MyApp::Controllers::PublicPages` which was in `lib/my_app/controllers/public_pages.rb` would become `MyApp::PublicPages` if moved to `app/controllers/my_app/public_pages.rb`)