# API Documentation
The API currently has 4 endpoints: Plans, Guidance, Templates, and Statistics.  In order to use the API, permissions for each endpoint must be given to your organization, and an API token must display on your 'edit profile' page.  This token is used to authenticate, and is passed through as an Authorization Token header in calls made to the API.  The API will always respond in JSON, and arguments to the Plans endpoint will also be in JSON.  

## Table of Contents
1. [Shared Headers](#shared-headers)
2. [Templates](#templates)
3. [Guidance](#guidance)
4. [Plans](#plans)
5. [Statistics](#statistics)

## Shared Headers
For all api calls, the following headers are expected:
 - “Authorization:Token token=<API_TOKEN>”
 - "Content-Type: application/json"

In the first, the <API_TOKEN> is found on the 'edit profile' page, as mentioned above.  This is used to authenticate the user, and determine which API endpoints they have the ability to use.

## Templates
| Command | Method | Route           | Description                                                      |
|---------|--------|-----------------|------------------------------------------------------------------|
| Index   | GET    |/api/v0/templates| Returns a list of all published templates, sorted by organization|
### Index
A call to this API Method will retrieve a list of all viewable DMPonline templates.  The output will be in the following format:
```javascript
{
    "templates": [
    {
        “organisation_name”:  <string>,
        “organisation_id”:    <integer>,
        "is_funder":          <boolean>,
        “organisation_templates”: [
        {
            “title”:        <string>,
            “id”:           <integer>,
            "description":  <string>,
        },
        {...},
        ],
        "customized_templates": [
        {
            "title":             <string>,
            "id":                <integer>,
            "customization_of":  <integer>,
            "description":       <string>,
        },
        {...},
        ],
    }, 
    {...}
    ]
}
```

## Guidance
| Command | Method | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| Index   | GET    |/api/v0/guidances | Returns a list of all guidances for your organisation, and the managing organisation, sorted by guidance group|
### Index
A call to this API method will return a list of all viewable guidances.  These will include your organisation's guidance, and any public guidance within the tool.  The guidance entries are sorted by guidance_group, and include information about the theme for a given guidance.  The response data will be in the following format:
```javascript
{
    "guidance_groups": [
    {
        "name":  <string>,
        "id":    <integer>,
        "optional":  <boolean>,
        "updated":   <datetime>,
        "guidances": [
        {
            "text":  <string>,
            "updated":  <datetime>,
            "themes": [
            {
                "title": <string>
            },
            {...}
            ]
        },
        {...}
        ]
    },
    {...}
    ]
}
```

## Plans
| Command | Method | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| Create  | POST   | /api/v0/plans    | Allows for the creation of a new plan based on passed parameters |
### Create
A call to this API method will result in the creation of a new plan according to the arguments passed in the request body.  The format of the arguments in the request body is JSON.  The "template_id" field takes in the id of one of the templates, which will be viewable from the Templates/index API method.  The title will be the title given to the plan.  The email passed, if a user exists on the tool with that email, will be used to determine the owner of the newly created plan.  That user must be from the same organisation as the one using the API, or an error will be generated.  If there is no user on the tool with that email, the plan will be created, and and invitation email will be generated and sent to them.  The request body takes the following form:
```javascript
{
    "template_id": <integer>,
    "plan":{
        "title": <string>,
        "email": <string>
    }
}
```
The response to this call will return some metadata about the newly created plan:
```javascript
{
    "plan": {
        "title":       <string>,
        "template":    <string>,
        "created_by":  <string>,
        "id":          <integer>,
        "created_at":  <datetime>
    }
}
```

## Statistics
| Command           | Method | Route                                | Description                                |
|-------------------|--------|--------------------------------------|--------------------------------------------|
| users_joined      | GET    | /api/v0/statistics/users_joined      | Number of users who have joined your organisation|
| using_template    | GET    | /api/v0/statistics/using_template    | Number of plans based off of un-customized templates your organisation has created |
| plans_by_template | GET    | /api/v0/statistics/plans_by_template | Number of plans created by your organisation's users, sorted by template|
| plans             | GET    | /api/v0/statistics/plans             | Generic metadata about all plans created by all users from your organisation |

All methods from the statistics endpoint will take additional arguments as query string in order to limit the dates between which the statistic is calculated.  Two arguments are accepted, both in the format of dates of the form YYYY-MM-DD, for example, 2017-04-01.  Arguments accepted are:
 - start_date
 - end_date

### Users Joined
This API method returns the number of users who have joined your organisation.  Return format is:
```javascript
{
    "users_joined":  <integer>
}
```

### Using Template
This API method returns the number of plans created, by any user of the tool, based on templates created by your organisation.  The return format is:
```javascript
{
    "templates": [
    {
        "template_name":  <string>
        "template_id":    <integer>
        "template_uses":  <integer>
    },
    {...}
    ]
}
```

### Plans By Template
This API method returns the number of plans created, by users of your organisation, ordered by template.  The return format is:
```javascript
{
    "templates": [
    {
        "template_name":  <string>
        "template_id":    <integer>
        "template_uses":  <integer>
    },
    {...}
    ]
}
```

### Plans
This API method returns metadata on all plans created by users of your organisation. This can be used to generate other statistics.  The return format is:
```javascript
{
    "plans": [
    {
        "id":           <integer>,
        "grant_number": <integer>,
        "title":        <string>,
        "template": {
            "title":  <string>,
            "id":     <integer>
        },
        "funder": {
            "name":  <string>
        },
        "principal_investigator": {
            "name":  <string>
        },
        "data_contact": {
            "info":  <string>
        },
        "description": <string>
    },
    {...}
    ]
}
```  