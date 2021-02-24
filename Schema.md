# DB Table and column descriptions

**As of v3.0.1 - 2021-02-24.**

***


Each table's corresponding model contains the full (and most current) details of the schema including default values, indexes and foreign key relationships.

We exclude the following generic Rails columns from the descriptions below since they are common to almost every table:
- id (integer) - Rails' unique identifier for the record
- created_at (datetime) - the datetime the record was created
- updated_at (datetime) - the datetime the record was last updated (via Rails!, some of the Rake tasks and manual DB updates are not reflected here)


## Annotations

The annotations table is used to store a Question's 'Example Answer' and it's question specific guidance (as opposed to themed guidance). The values in this table get displayed on the 'Write Plan' tab. An 'Example Answer' appears directly under the question's answer section. The 'Guidance' will appear on the 1st tab of the Guidance section.

Columns:
- text (text) - The content of the example answer or guidance
- type (integer) - Whether the content is an `example_answer` or `guidance`
- org_id (integer) - Foreign key to the org who created the content. Typically the creator of the template or in the case of a cusotmization, the org who is customizing the template
- question_id (integer) - Foreign key to the related question
- versionable_id (string) - A unique id used when versioning the Template

## Answers

Table that stores a DMP's answers

Columns:
- lock_version (integer) - Used to 'lock' an answer to prevent collisions when multiple users are updating the same plan
- text (text) - The content of the answer
- label_id (string) - _TODO: This appears to be unused and should be deleted_
- plan_id (integer) - Foreign key to the associated Plan
- question_id (integer) - Foreign key to the associated Question
- user_id (integer) - Foreign key to the user who last updated the content

## ApiClients

System/application clients of the >= v1 API (as opposed to Org Admins) 

Columns:
- name (string) - A unique name for the client (used by the client in their 'Server-Agent' header when accessing the API)
- homepage (string) - The system/application homepage (for reference)
- contact_name (string) - The primary tech contact for the API integration
- contact_email (string) - The primary tech contact's email address (the system uses this when emailing credentials)
- client_id (string) - A unique id used to for API auth
- client_secret (string) - A unique value used for API auth
- last_access (datetime) - The timestamp of the client's last access to the API
- org_id (integer) - An optional foreign key to an associated Org

## Conditions

The table that stores the config/rules for a conditional template question. For example if the user answers 'no' to a question like 'Will you preserve your data' subsequent questions like 'What repository will you deposit your data?' would be hiddden. A question can also trigger an email message for example if the user identified a repository they are going to use, an email could be sent to the repository contact letting them know that a large submission is coming their way.

Columns:
- question_id (integer) - Foreign key to the question that triggers the condition
- number (integer)
- action_type (integer) - Enum value defining whether the trigger is removing questions or emailing
- option_list (text) - the responses to the question that invoke this trigger
- remove_data (text) - the array of subsequent question ids to be hidden/removed
- webhook_data (text) - The email info stored as JSON

## Contributors

This table stores the information of a research project's contributors (e.g. principal investigators, data curators, etc.)

Columns:
- firstname (string) - The contributor's given name
- surname (string) - The contributor's surname
- email (string) - The contributor's contact email
- phone (string) - The contributor's contact phone number (this is not shared externally)
- roles (integer) - A Bitflag value that stores the contributor's role(s) on the project
- org_id (integer) - Foreign key to the Org the contributor is affiliated with
- plan_id (integer) - Foreign key to the associated Plan

## Departments

Stores the departments associated with the Org. User's can associate themselves and Org Admins can associate their Users to departments

Columns:
- code (string) - An abbreviation to identify the department
- name (string) - The full name of the department
- org_id (integer) - The foreign key to the parent Org

## ExportedPlans

A table that logs an entry every time a user downloads their plan as a PDF. _TODO: This seems to only log an entry when its a PDF download and does not record the user_id. Since it doesn't log the user_id would it not be better to keep track of these as `plan_id, download_type, nbr_downloads` if we want to keep track of these metrics?_

Columns:
- format (string) - The type of download, seems to only record 'pdf' at the moment, see note above
- phase_id (integer) - The phase of the plan that was downloaded
- plan_id (integer) - The associated Plan
- user_id (integer) - The User who requested the download. Seems to always be nil, see note above.

## GuidanceGroups

A way to group guidance into logical chunks. A common example would be to have an Org's primary guidance for all users in one group and then a group containing guidance that would only be applicable to a particular department or school (e.g. a medical or law school)

Columns:
- name (string) - A name for the group. User's will see this when selecting which sets of guidance they want to see for their Plan
- optional_subset (boolean) - Used to designate that the group is a subset of the primary group (see example above). _TODO: It would be nice to connect these groups to departments_
- published (boolean) - Determines whether or not the User is able to select this set of guidance
- org_id (integer) - Foreign key to the associated Org

## Guidances

The table that stores 'themed' guidance. Themed guidance is guidance that is tagged to specific themes so that it is displayed next to questions that have the same theme association. For example: "Our University prefers that all biologic data is deposited in the UniBio repository" could be associated to the 'Data Preservation" theme so that it would appear next to any questions with that theme on ANY template.

Columns:
- published (boolean) - Whether or not the guidance will be visible to the user 
- text (text) - The content of the guidance
- guidance_group_id (integer) - The associated GuidanceGroup

## IdentifierSchemes

This table is used to identify specific schemes that various identifiers are derived from (e.g. ORCID, ROR, Shibboleth, etc.). These are used in two primary scenarios: A) when an identifier has a specific pattern and is produced/managed by an external organization like ORCID (e.g. http://orcid.org/0000-0000-0000X) and B) when the identifier has special meaning or association to a service or code within the system and we need to store related information about the relationship it has to an external service (e.g. Shibboleth entityIDs). There are several Rake tasks in `lib/tasks` that can be used (along with the `db/seeds.rb` file) to populate some of these common record.

Columns:
- active (boolean) - whether or not the scheme is active (for use with scenario B outlined above)
- description (string) - a description of the scheme for reference
- context (integer) - Bitflag to tell how the scheme's identifiers are used: authentication (e.g. shibboleth), org identification (e.g. shibboleth or ror), plan identification (forthcoming), user identification (e.g. shibboleth or orcid), contributor identification (e.g. orcid)
- logo_url (text) - The location of the corresponding logo. _TODO: See if this is needed. Due to x-origin issues we need to store and supply logos from the same server_
- name (string) - The unique name for the scheme
- user_landing_url (string) - The landing page prefix for the identifier which will be prepended to identifiers when we do not have them. For example if the API receives an ORCID for '0000-0000-0000X' without the 'http://orcid.org/'

## Identifiers

A polymorphic table that stores various external identifiers used throughout the system. This table replaces the old `user_identifiers` and `org_identifiers` 

Note that it is possible to store identifiers that have no corresponding IdentifierScheme.

Columns:
- attrs (text) - A place to store other useful information about the identifier for reference purposes
- identifiable_type (string) - The type of model the identifier is associated with (e.g. 'Org' or 'Contributor')
- value (string) - The value of the identifier.
- identifiable_id (integer) - The foreign key of the associated model
- identifier_scheme_id (integer) - The associated IdentifierScheme (optional)

## Languages

This table contains the list of languages that are available for your application. 

They MUST correspond with languages that you have defined/available in the `config/locale` and `config/locales` directories! See the [Translations Wiki](https://github.com/DMPRoadmap/roadmap/wiki/Translations) for details on how to setup specific language support.

Columns:
- abbreviation (string) - The ISO code for the language (e.g. 'fr', 'pr-BR')
- default_language (boolean) - Identifies the default language for visitors of your site
- description (string) - A description for reference 
- name (string) - This appears in the language selection menu (e.g. 'Português (Brasil)')

## Notes

This table stores all comments made on a Plan whether it is from a collaborator or during the feedback/review process.

Columns:
- archived (boolean) - Notes are not deleted just hidden by setting this flag
- archived_by (integer) - The User associated with 'removing' the note
- text (text) - The content of the comment/note
- answer_id (integer) - The associated Answer

