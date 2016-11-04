DMPRoadmap allows you to easily add new OAuth Providers to your installation. Simply update the locale files with the appropriate messaging and logo and then add the configuration keys to the database. The system will automatically register the callback routing for you and will update the User Profile page so that your users can begin linking their account to the new service.

## Adding a new Provider

- Add an entry to each of the /config/locales/*.yml files.
- Add an entry to the identifier_schemes table
- Restart the rails server

## Removing a Provider

- Remove the entry from the identifier_schemes table
- Restart the rails server

## Troubleshooting