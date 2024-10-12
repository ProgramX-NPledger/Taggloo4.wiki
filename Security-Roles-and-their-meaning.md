Taggloo supports ASP.NET Identity authentication and authorization, including the Roles infrastructure. The Roles supported by Taggloo and what they mean are summarized below.

## `administrator`

Used for administration and management functions which can fundamentally affect the site's operation. **Do not assign this role to Users that you do not trust.** This role can provide access to re-run code and delete data.

* Can log in to administration area
* Can access Hangfire Dashboard
* Can delete Dictionaries

### API endpoints

* `GET api/v4/dictionaries`
* `POST api/v4/dictionaries`
* `DELETE api/v4/dictionaries`
* `GET api/v4/languages`
* `POST api/v4/languages`
* `GET api/v4/words`

## `dataExporter`

Used to export data from Taggloo. This user can use the following functions:

* Administration dashboard

### API endpoints

* `GET api/v4/dictionaries`
* `GET api/v4/languages`
* `GET api/v4/words`

## `dataImporter`

Used to import data into Taggloo. This user can use the following functions:

* Administration dashboard

### API endpoints

* `POST api/v4/dictionaries`
* `POST api/v4/words`
* `PATCH api/v4/words`

## `translator`

Can perform translation functions.

### API endpoints

* `GET api/v4/languages`

