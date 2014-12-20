We need two types of user to operate Beendu Service
1. Beendu deployer database user admin. This should be create dfrom localhost of the database

use admin
db.createUser(
  {
    user: "siteUserAdmin",
    pwd: "reallyStrongPa$$w0rd!",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
)


2. Project database readwrite user. This should be created by siteUserAdmin:

db.createUser(
  {
    user: "admin",
    pwd: "userSuppliedPas$w0rd!",
    roles: [ { role: "readWrite", db: "cosmos" } ]
  }
)

The cosmos service should use this user to connect to the database.