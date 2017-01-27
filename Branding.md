DMPRoadmap provides you with the ability to make general customizations to your installation.

To modify your installation:
- **Stylesheets, Javascript files and Images** are stored in the lib/assets directory. To override them, simply place a copy of the file (be sure to retain the directory structure, for example app/assets/javascripts/application.js instead of app/assets/application.js) and make your changes.
- **Views** the base application_controller.rb is designed to look inside the app/views/branded directory before looking in the standard controller directories. To override a view just place a copy of it in the branded folder and make your changes (be sure to retain the directory structure, for example app/views/branded/devise/registrations/new.html.erb instead of app/views/branded/new.html.erb)
- **Static Page Content** The content that appears on the public facing pages of the system are located in config/locales/static_pages/ simply modify your files to make changes
- **Application name ** The application name and other common variables are stored in config/branding.yml

The changes listed above are excluded from the Git repository by default, so there is no fear of accidentally submitting your changes back to this project.