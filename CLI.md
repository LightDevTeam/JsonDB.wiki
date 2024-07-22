## JSONDB Command Line Manager

Manage your JSONDB database from the command line.

### Usage:

```
php CLI.php <command> [options]
```

### Available Commands:

* **user**: Manage users
    * **create**: Create a new user.
        * Options:
            * `-u <username>`: Username (required)
            * `-j <jurisdiction>`: User's jurisdiction (required)
            * `-p <password>`: User's password (required)
    * **delete**: Delete an existing user.
        * Options:
            * `-u <username>`: Username (required)
    * **change-password**: Change a user's password.
        * Options:
            * `-u <username>`: Username (required)
            * `-p <new_password>`: New password (required)
    * **change-jurisdiction**: Change a user's jurisdiction.
        * Options:
            * `-u <username>`: Username (required)
            * `-j <new_jurisdiction>`: New jurisdiction (required)

* **state**: View database state (details to be implemented)