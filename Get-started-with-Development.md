
# Clone

# Configuration

## Configure secrets

In the `Taggloo4.Web` project directory, create a User Secrets command using:

`dotnet user-secrets init --id c432025f-c1d4-4db1-8060-ab1ba0934cb8`

Thie creates a user secrets file and binds it to the unique identifier used by the `.csproj` file.

Add the configuration string to your local SQL Server instance using:

`dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Data Source=(localdb)\mssqllocaldb; Database=Taggloo4; Trusted_Connection=True; MultipleActiveResultSets=true"`


