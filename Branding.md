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

**Always do your work in a separate branch from the standard master/development/contributions branches in the DMPRoadmap codebase**

### Creating a subdirectory for your changes and updating the core code to use your files instead of its own 

Example: The DMPTool needed to change the layout of the Home page and the application's menu system.

Since this type of customization made extensive changes to several of the application's views it made sense for us to create copies of those files. If any changes are made to the underlying DMPRoadmap code for these files we can manually update our copies if applicable. 
```bash
contents of app/views/
  - dmptool/
      - _footer.html.erb
      - _header.html.erb
  - _branding.html.erb
  _ _footer.html.erb
  - _header.html.erb
  - application.html.erb
```
The `app/views/layouts/application.html.erb` file was then updated to use our customized versions of the header and footer. `<%= render partial: "layouts/dmptool/header" %>`

**Pros:** The custom code is isolated and would not be accidentally broken by a change in the core codebase. The only change we need to worry about when syncing up with the DMPRoadmap codebase are the lines in `application.html.erb` that point to our customized copies. It makes it a bit easier to share your customization with other members of the community since the code is isolated.

**Cons:** When the underlying DMPRoadmap code changes you need to pay closer attention to the release notes to see if a change was made to one of the files you copied and if so you would need to manually update your customized copy.

### Directly changing/overriding the core codebase

If you only need to make small changes to the codebase we recommend that you simply update the core file. For example the DMPTool 's user base is more familiar with the term 'Funder Requirements' than 'DMP Templates' so we directly updated the title of that page. 

**Pros:** It is easier to implement this type of customization and easier for others to see your customization since it has been made to the original file(s)
**Cons:** If your changes are complex it may become difficult to resolve conflicts with the DMPRoadmap codebase over time. Its easy to miss your customization being overridden by the latest DMPRoadmap code changes.
