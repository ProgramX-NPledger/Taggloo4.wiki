
## Get the latest version

Don't forget to get the latest version of the code (for your current branch). From any folder in the repository, update your local Git repository using:

`git pull origin` (assuming `origin` is pointing to GitHub)

## Update your database schema

There may be changes to the database and its schema. Be sure to update your local copy by running (from the `API` project folder:

`dotnet ef database update`
