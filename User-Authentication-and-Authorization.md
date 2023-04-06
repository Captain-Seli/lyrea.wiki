As a user, I want to create an account on the Lyrean Companion Application so that I can log in and access the features that are available to me.

**Requirements:**

* The application should have a registration page where users can create a new account by providing a username, email address, and password.
* Passwords should be securely stored in the database using hashing and salting techniques.
* The application should have a login page where users can enter their username and password to access their account.
* The application should have a password recovery feature that allows users to reset their password if they forget it.
* The application should have different levels of access based on the user type (player or DM).
* Players should have limited access to certain features, such as monster stat blocks (only for monsters they have encountered in-game).
* DMs should have access to all features, including the ability to add or modify monsters, NPCs, and locations in the database.