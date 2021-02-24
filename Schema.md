# DB Table and column descriptions

**As of v3.0.1 - 2021-02-24.**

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
- label_id (string) - Unused and should be deleted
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

