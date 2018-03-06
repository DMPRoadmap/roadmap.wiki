## Overview

If you are installing your own instance of DMPRoadmap it is likely that you will want to add your own branding. Following these basic guidelines will help ensure that your codebase is able to be kept up to date with the latest DMPRoadmap codebase:

- Create a new branch for your own branding/customizations `git checkout -b my-dmp-app` 
- Make your changes (see below for specific recommendations for different file types)
- Use this new branch when deploying your application to your server
- Keep your branch up to date as new releases of DMPRoadmap come out. `git checkout master` and `git pull origin master` followed by `git checkout my-dmp-app` and `git merge master`. 
- Git will tell you if there are any conflicts. If so resolve them and do a `git add path/to/file.extension` and `git merge --continue` to finalize the merge.

## Basic branding
### Stylesheets
- Rather than modifying the core DMPRoadmap stylesheets we recommend that you add a new one and set it up to override the core stylesheets. For example, create a new `lib/assets/stylesheets/my-dmp-app.scss` and then add the following line to the end of the root `lib/assets/stylsheets/application.scss` file. This will ensure that your styles are loaded properly. It also means that the one line of code you added to application.scss is the only thing you need to worry about keeping in sync with the core codebase

### Images
- If you just want to use your own logo instead of the DMPRoadmap logo, we recommend simply replacing `lib/assets/images/logo.png`. Be sure that your replacement is a PNG format and its dimensions are similar to the original file.

## Customizations

If you have a need to customize the codebase further you can approach your changes in several different ways. The key though is to determine what will work best for your team and enable you to keep your code in sync with the core DMPRoadmap codebase on a regular basis without compromising your local customizations. 

The direction you choose will largely be based on the complexity of the customization. In some situations you will have a mixture of both approaches. Whatever you do, be sure to document your changes carefully.

### Creating a subdirectory for your changes and updating the core code to use your files instead of its own 

Example: The DMPTool needed to change the layout of the Home page and the application's menu system.

Since this type of customization made extensive changes to several of the application's views it made sense for us to create copies of those files. If any changes are made to the underlying DMPRoadmap code for these files we can manually update our copies if applicable. 

 

**Pros:** The custom code is isolated and would not be accidentally broken by a change in the core codebase. It makes it a bit easier to share your customization with other members of the community since the code is isolated.

**Cons:** When the underlying DMPRoadmap code changes you need to pay closer attention to the release notes to see if a change was made to one of the files you copied and if so you would need to manually update your customized copy.

### Directly changing/overriding the core codebase



### Javascript Files
- 

All of the application's assets are stored in `lib/assets` and managed by Webpack. If you need to 

To modify your installation:
- **Stylesheets, Javascript files and Images** are stored in the lib/assets directory and managed by Webpack. We recommend that you  
- **Views** the base application_controller.rb is designed to look inside the app/views/branded directory before looking in the standard controller directories. To override a view just place a copy of it in the branded folder and make your changes (be sure to retain the directory structure, for example app/views/branded/devise/registrations/new.html.erb instead of app/views/branded/new.html.erb)
- **Application name** The application name and other common variables are stored in config/branding.yml

The changes listed above are excluded from the Git repository by default, so there is no fear of accidentally submitting your changes back to this project.