
# Authentication



# Authorization

## Roles

Separating Roles by function allows segregation of responsibilities and access for different consumers. 

### Manager

Access to management functions, eg. performing indexing, etc.

### Translator

Access to translation functions. This is a default Role applied to all web site users.

### CanCreateUser

Ability to create a new User. This Role can should not be given to individual users unless they should be able to create new Users - potentially in bulk. Therefore, this should be limited to a guest/anonymous user capacity.

### DataImporter

Ability to import data into the Taggloo database. This will be required for automated access to the API for purposes of bulk importing.

### DataExporter

Ability to export data in bulk from the Taggloo database. Implementation of data egress opportunities must be respectful of protecting against bulk data export, or implement throttling limits where appropriate.

