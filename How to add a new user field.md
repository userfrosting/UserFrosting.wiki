#How to add a new user field
The most common question we get on the UserFrosting issues page is "how can I add another user field?"  For this tutorial, we will assume that you simply want to create a new field for users that will show up on the registration page, and that can be made visible to administrators when they view the users' details.  Please make sure you understand how this basic process works before attempting to make more complicated extensions.

## Step 1: Add a new column to the `users` table
First, you will need to add a new column to the `users` table.  If you are using phpmyadmin, this is done by going to *(your database name here)*->uf_users->structure, and clicking "Go" at the bottom:

![phpmyadmin - adding a new column](https://github.com/alexweissman/UserFrosting/blob/master/screenshots/demo-add-field-db.png)

It will then allow you to add a new field.  Let us suppose we want a simple text field with the name `city`.  We will make this a variable of type `varchar`, which is essentially a string variable, with a maximum length of 100.  You may, of course, create `int`, `date`, and other types of variables as well.  Give the field a default value - "Springfield", and click "Save":

![phpmyadmin - example new field](https://github.com/alexweissman/UserFrosting/blob/master/screenshots/demo-example-new-field-db.png)

For other SQL clients, please consult their documentation on altering the structure of a table.  You can also add new columns by directly running a SQL command, please see the MySQL documentation for details.

## Step 2: Add the field to the CRUD functions

Next, we need to tell UF how to interact with this new database column.  There are four basic types of interactions, known as **CRUD** - **C**reate, **R**ead, **U**pdate, **D**elete.  There are of course, other ways to operate on database information as well, but these are the simplest and most common operations.  To do this, we will modify the file `models/db_functions.php`.  In future iterations of UserFrosting, we hope to make this functionality automatic when you add a new column to the database, but for now it must be done manually.

### Create

First, let's tell UF how to insert the new field into the database when a new user is created.  This is done in the function `addUser` (please find this in your `db_functions.php`).  You'll want to add your new field as a parameter, and then add it to the query.  The changes you need to make are in **bold**:
<pre>
// Add a user to the database
function addUser($user_name, $display_name, $title, $password, $email, $active, $activation_token, <b>$city</b>){
    try {
        global $db_table_prefix;
        
        $db = pdoConnect();
            
        $query = "INSERT INTO ".$db_table_prefix."users (
            user_name,
            display_name,
            password,
            email,
            activation_token,
            <b>city</b>,
            last_activation_request,
            lost_password_request,
            lost_password_timestamp,
            active,
            title,
            sign_up_stamp,
            last_sign_in_stamp
            )
            VALUES (
            :user_name,
            :display_name,
            :password,
            :email,
            :activation_token,
            <b>:city</b>,
            '".time()."',
            '0',
            '".time()."',
            :active,
            :title,
            '".time()."',
            '0'
            )";
    
        $sqlVars = array(
            ':user_name' => $user_name,
            ':display_name' => $display_name,
            ':title' => $title,
            ':password' => $password,
            ':email' => $email,
            ':active' => $active,
            ':activation_token' => $activation_token,
            <b>':city' => $city</b>
        );
    
        $stmt = $db->prepare($query);
    
        if (!$stmt->execute($sqlVars)){
            // Error: column does not exist
            return false;
        }
        
        $inserted_id = $db->lastInsertId();
        
        $stmt = null;
    
        return $inserted_id;

    } catch (PDOException $e) {
      addAlert("danger", "Oops, looks like our database encountered an error.");
      error_log("Error in " . $e->getFile() . " on line " . $e->getLine() . ": " . $e->getMessage());
      return false;
    } catch (ErrorException $e) {
      addAlert("danger", "Oops, looks like our server might have goofed.  If you're an admin, please check the PHP error logs.");
      return false;
    }
}
</pre>

Make sure you check for correct usage of commas, etc.  Notice that we use a placeholder in the query, and then use PDO to prepare the query with the `$sqlVars` array.  It is **extremely** important to do this, instead of directly interpolating the variables in the query.  Interpolating variables directly in your query leaves you open to [SQL injection attacks](http://www.userfrosting.com/security.html#sql-inject).

### Read

Next, we will tell UF how to load the new field when it loads information for a new user.  This is done in the functions `fetchUser`, `fetchAllUsers`, `fetchGroupUsers`, and `fetchUserAuth`.  You will want to make the following changes (in bold):

#### fetchAllUsers

<pre>
function fetchAllUsers($limit = null){
    try {
        global $db_table_prefix;

        $results = array();

        $db = pdoConnect();

        $sqlVars = array();

        $query = "select {$db_table_prefix}users.id as user_id, user_name, display_name, email, title, sign_up_stamp, 
        last_sign_in_stamp, active, enabled, primary_group_id, <b>city</b> from {$db_table_prefix}users";

        $stmt = $db->prepare($query);
        $stmt->execute($sqlVars);

        if (!$limit){
            $limit = 9999999;
        }
        $i = 0;
        while ($r = $stmt->fetch(PDO::FETCH_ASSOC) and $i < $limit) {
            $id = $r['user_id'];
            $results[$id] = $r;
            $i++;
        }

        $stmt = null;
        return $results;

    } catch (PDOException $e) {
        addAlert("danger", "Oops, looks like our database encountered an error.");
        error_log("Error in " . $e->getFile() . " on line " . $e->getLine() . ": " . $e->getMessage());
        return false;
    } catch (ErrorException $e) {
      addAlert("danger", "Oops, looks like our server might have goofed.  If you're an admin, please check the PHP error logs.");
      return false;
    }
}
</pre>

#### fetchUser

<pre>
function fetchUser($user_id){
    try {
      global $db_table_prefix;
      
      $results = array();
      
      $db = pdoConnect();
      
      $sqlVars = array();
      
      $query = "select {$db_table_prefix}users.id as user_id, user_name, display_name, email, title, sign_up_stamp,
      last_sign_in_stamp, active, enabled, primary_group_id, <b>city</b> from {$db_table_prefix}users where {$db_table_prefix}users.id = :user_id";
      
      $sqlVars[':user_id'] = $user_id;
      
      $stmt = $db->prepare($query);
      $stmt->execute($sqlVars);
      
      if (!($results = $stmt->fetch(PDO::FETCH_ASSOC))){
          addAlert("danger", "Invalid user id specified");
          return false;
      }
      
      $stmt = null;
    
      return $results;
      
    } catch (PDOException $e) {
      addAlert("danger", "Oops, looks like our database encountered an error.");
      error_log("Error in " . $e->getFile() . " on line " . $e->getLine() . ": " . $e->getMessage());
      return false;
    } catch (ErrorException $e) {
      addAlert("danger", "Oops, looks like our server might have goofed.  If you're an admin, please check the PHP error logs.");
      return false;
    }
}
</pre>

#### fetchUserAuth

<pre>
function fetchUserAuth($column, $data){    
    try {
        global $db_table_prefix;
        
        $results = array();
        
        $db = pdoConnect();
        
        $sqlVars = array();
        
        $query = "SELECT 
            id,
            user_name,
            display_name,
            password,
            email,
            activation_token,
            last_activation_request,
            lost_password_request,
            lost_password_timestamp,
            active,
            title,
            sign_up_stamp,
            last_sign_in_stamp,
            enabled,
            primary_group_id,
            <b>city</b>
            FROM ".$db_table_prefix."users
            WHERE
            $column = :data
            LIMIT 1";
            
        $stmt = $db->prepare($query);
        
        $sqlVars[':data'] = $data;
        
        $stmt->execute($sqlVars);
          
        if (!($results = $stmt->fetch(PDO::FETCH_ASSOC))){
            // The user does not exist
            return false;
        }
        
        $stmt = null;
        return $results;
      
    } catch (PDOException $e) {
      addAlert("danger", "Oops, looks like our database encountered an error.");
      error_log("Error in " . $e->getFile() . " on line " . $e->getLine() . ": " . $e->getMessage());
      return false;
    } catch (ErrorException $e) {
      addAlert("danger", "Oops, looks like our server might have goofed.  If you're an admin, please check the PHP error logs.");
      return false;
    } catch (RuntimeException $e) {
      addAlert("danger", "Oops, looks like our server might have goofed.  If you're an admin, please check the PHP error logs.");
      error_log("Error in " . $e->getFile() . " on line " . $e->getLine() . ": " . $e->getMessage());
      return false;
    }
}
</pre>

#### fetchGroupUsers

<pre>
// Fetch user information for a specified group
function fetchGroupUsers($group_id) {
    try {
        global $db_table_prefix;
        
        $results = array();
        
        $db = pdoConnect();
        
        $sqlVars = array();
        
        $query = "SELECT {$db_table_prefix}users.id as user_id, user_name, display_name, email, title, sign_up_stamp,
            last_sign_in_stamp, active, enabled, primary_group_id, <b>city</b>
            FROM ".$db_table_prefix."user_group_matches,".$db_table_prefix."users
            WHERE group_id = :group_id and ".$db_table_prefix."user_group_matches.user_id = ".$db_table_prefix."users.id
            ";
        
        $stmt = $db->prepare($query);    

        $sqlVars[':group_id'] = $group_id;
        
        if (!$stmt->execute($sqlVars)){
            // Error
            return false;
        }
            
        while ($r = $stmt->fetch(PDO::FETCH_ASSOC)) {
              $id = $r['user_id'];
              $results[$id] = $r;
        }
        $stmt = null;
          
        return $results;
          
    } catch (PDOException $e) {
      addAlert("danger", "Oops, looks like our database encountered an error.");
      error_log("Error in " . $e->getFile() . " on line " . $e->getLine() . ": " . $e->getMessage());
      return false;
    } catch (ErrorException $e) {
      addAlert("danger", "Oops, looks like our server might have goofed.  If you're an admin, please check the PHP error logs.");
      return false;
    }
}
</pre>


## Step 3: Add the field to the secure functions


## Step 4: Add the field to the API pages


## Step 5: Add the field to the registration page

Now that you have created the field in the database, let us see if we can make it possible for users to specify the field when they register.  To do this, we will modify `register.php`.  UserFrosting uses the [Bootsole](https://github.com/alexweissman/bootsole) templating system to render forms.  This allows you to quickly add fields without mucking around a lot with the HTML.


## Step 6: Add the field to the user management page



## Step 7 (optional): Add the field to the user list table


