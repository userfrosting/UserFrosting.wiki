So I've been porting the CRM system for my business over to butterflyknife, and I'm trying to take notes as I go. I started by adding two new fields for users, pay_rate and pay_type. To do this, I had to change the following files/functions:

    (database columns)
    form_user.php
    db_functions.php > fetchUser, fetchAllUsers, fetchGroupUsers, fetchUserAuth, addUser
    widget-users.js (see data in table)    // No longer necessary to change since we now serialize the entire form
    create_user.php
    update_user.php
    secure_functions.php > createUser, updateUserPayRate, updateUserPayType
    en.php (error messages)

I had to change code in at least 13 different places to fully implement the new fields, and it took me about an hour. However, keep in mind that this covers the full nine yards, with rendering the fields on forms, validating data on both client- and server- sides, controlling access, etc.

I noticed that most of the code I had to add fell into one of four categories:

    rendering data in tables, forms, etc
    passing data from one function to another
    validating data
    inserting/loading data to/from DB

### Current status

The `FormBuilder` and `TableBuilder` classes make it tremendously easier to implement the rendering.  However, we still need to tackle the DB and validation layers.

### Future Goals

I'm thinking that we could at least reduce the coding burden by abstracting user management a bit, perhaps by coming up with more generic functions for the basic tasks of DB, validation, and rendering. Then we could separate out the specifics of the fields, perhaps an XML document. We could imagine the ideal scenario, where a developer simply adds the columns to the DB, and then adds information about those columns to the XML document.