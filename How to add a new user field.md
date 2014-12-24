#How to add a new user field
The most common question we get on the UserFrosting issues page is "how can I add another user field?"  For this tutorial, we will assume that you simply want to create a new field for users that will show up on the registration page, and that can be made visible to administrators when they view the users' details.  Please make sure you understand how this basic process works before attempting to make more complicated extensions.

## Step 1: Add a new column to the `users` table
First, you will need to add a new column to the `users` table.  If you are using phpmyadmin, this is done by going to *(your database name here)*->uf_users->structure, and clicking "Go" at the bottom:

![phpmyadmin - adding a new column](https://github.com/alexweissman/UserFrosting/blob/master/screenshots/demo-add-field-db.png)

It will then allow you to add a new field.  Let us suppose we want a simple text field with the name `city`.  We will make this a variable of type `varchar`, which is essentially a string variable, with a maximum length of 100.  You may, of course, create `int`, `date`, and other types of variables as well.  Give the field a default value - "Springfield", and click "Save":

![phpmyadmin - example new field](https://github.com/alexweissman/UserFrosting/blob/master/screenshots/demo-example-new-field-db.png)

For other SQL clients, please consult their documentation on altering the structure of a table.  You can also add new columns by directly running a SQL command, please see the MySQL documentation for details.

## Step 3: Add the field to the CRUD functions

Next, we need to tell UF how to interact with this new database column.  There are four basic types of interactions, known as **CRUD** - **C**reate, **R**ead, **U**pdate, **D**elete.  There are of course, other ways to operate on database information as well, but these are the simplest and most common operations.  To do this, we will modify the file `models/db_functions.php`.


## Step 4: Add the field to the API pages


## Step 5: Add the field to the registration page

Now that you have created the field in the database, let us see if we can make it possible for users to specify the field when they register.  To do this, we will modify `register.php`.  UserFrosting uses the [Bootsole](https://github.com/alexweissman/bootsole) templating system to render forms.  This allows you to quickly add fields without mucking around a lot with the HTML.


## Step 6: Add the field to the user management page



## Step 7 (optional): Add the field to the user list table


