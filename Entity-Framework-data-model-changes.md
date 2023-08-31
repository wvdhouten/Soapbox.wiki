# Introduction
Soapbox makes use of Sqlite for its data storage. For reasons of modularity & customizability, the entire Sqlite and accompanying Entity Framework ORM has been wrapped in their own project. For that reason the migration and update commands cannot be run as you would normally, they need to be ran from the Sqlite project, while referencing the Web project as its startup project.

# Adding a migration
From the `Soapbox.DataAccess.Sqlite` directory, you can add a new EF migration using the following command:
```
dotnet ef migrations add {MigrationName} -s ../Soapbox.Web
```

# Updating the database
From the `Soapbox.DataAccess.Sqlite` directory, you can update the database using the following command:
```
dotnet ef database update -s ../Soapbox.Web
```

# Removing the last migration
In some scenarios, you might have made a mistake in a migration, or have made an incomplete migration and want to fix it. From the `Soapbox.DataAccess.Sqlite` directory, you can remove the latest migration using the following command:
```
dotnet ef migrations remove -s ../Soapbox.Web
```

# Rolling back a migration
In case you want to remove a migration, but the database has already been updated, you'll need to perform a rollback to the appropriate migration. From the `Soapbox.DataAccess.Sqlite` directory, you can remove the latest migration using the following command:
```
dotnet ef database update -TargetMigration:{MigrationName}
```