Taggloo is designed to be used to provide translation services between any two languages. Before it is suitable for use by administrators or end-users, it must be initialised.

# Installation

(content)

# Initialisation

The site has been built using Entity Framework, using code-first migrations. Therefore, upgrades and most initialisation is automatic on intial start-up of the site. However, this will not cover user security and base configuration, which are either sensitive or require manual configuration. Site initialisation is effected by placing a `siteInitialisation.json` file at the web-root, which will:

* Create the required Roles (`adminnistrator`. `daatExporter`, `dataImporter` and `translator`)
* Create the users within the `siteInitialisation.json` file and assign to the appropriate roles
* Create the required Languages

A `siteInitialisation.json` file looks like:

```
{
  "Users": 
    [
      {
        "UserName": "administrator",
        "AssignToRoles": "administrator",
        "Password": "AReally$trongPassword123"
      },
      {
        "UserName": "dataExporter",
        "AssignToRoles": "dataExporter",
        "Password": "AReally$trongPassword123"
      },
      {
        "UserName": "dataImporter",
        "AssignToRoles": "dataImporter",
        "Password": "AReally$trongPassword123"
      },
      {
        "UserName": "translator",
        "AssignToRoles": "translator",
        "Password": "AReally$trongPassword123"
      },
      {
        "UserName": "guest",
        "AssignToRoles": "translator",
        "Password": "AReally$trongPassword123"
      }
    ],
  "Languages": [
    {
      "IetfLanguageTag": "en-GB",
      "Name": "British English"
    },
    {
      "IetfLanguageTag": "gv-GV",
      "Name": "Manx Gaelic"
    }
  ]
}
```

This file:
* configures the `administrator`, `dataExporter`, `dataImporter`, `translator` and `guest` users, assigning each to the appropriate Roles
* configures two (and exactly two) Languages for base  configuration purposes.

Once the site initialisation is complete, it is possible to configure the site using the administration tools. **After first run, the `siteInitialisation.json` file should be deleted**. Site initialisation is incremental and leaving the file in place will pose no risk to site reinitialisation or secret leakage, though will generate warnings in logs.
