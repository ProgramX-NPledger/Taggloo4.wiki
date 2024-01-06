
# Authentication



# Authorization

## Roles

Separating Roles by function allows segregation of responsibilities and access for different consumers. 

### Manager

Access to management functions, eg. performing indexing, etc.

### Translator

Access to translation functions. This is a default Role applied to all web site users.

### DataImporter

Ability to import data into the Taggloo database. This will be required for automated access to the API for purposes of bulk importing.

### DataExporter

Ability to export data in bulk from the Taggloo database. Implementation of data egress opportunities must be respectful of protecting against bulk data export, or implement throttling limits where appropriate.

