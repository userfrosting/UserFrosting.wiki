You had your project allready going on 0.3.0 and now you want to install 0.3.1 and move your project there? Where is everything? What happened

**To migrate your database:**
Please use the upgrade script, available at https://github.com/userfrosting/Upgrade (courtesy of @Netrilix).

###You get an error message when you run after install?
1) edit config-userfrosting-example.php and rename to config-userfrosting.php, also edit initialize.php as needed.
1.5) email error messages? change 'smtp' on [This line](https://github.com/alexweissman/UserFrosting/blob/master/userfrosting/config-userfrosting-example.php#L49) to something else. (yes, 0.3.1. now is able to send email.)

###//PUBLIC 
2) Get /public folder ready with all unique img, js, etc that you added to 0.3.0

###Templates folders, what happened to commons?
3) the default theme now has the commons folder somwhere in there... what this means for you can vary but at a high level you should be able to create a new theme folder in 0.3.1, name it something **memorable**, then copy the /themes and /common folders you had in 0.3.0 inside the new **memorable** folder in 0.3.1

###Is it working?
4)login and create a new group called **test migration users**, point it to your **memorable** theme and change 'dashboard' to something else like **newboard**

5)create a new user called **ctd** crash test dummy, keep it in the users group but also assign it to the **test migration users** group, make that one it's primary (click the home icon) group.

6) go to your 0.3.1 index.php and update all your routes... 

.... or if you're following along as an example for this wiki then just change '/zerg/?' to '/newboard/?' and change $app->render('users/zerg.twig')  to $app->render('**memorable**/common/dashboard.html')

6.1)*read below

###And that's it, you now get a sense on high level steps to migrate.

---

*This how to currently assumes that [issue 446](https://github.com/alexweissman/UserFrosting/issues/446) will be resolved, if you are following the how-to before that is solved then you also need to go into your database and add a new line in the table uf_authorize_group for the hook uri_zerg like this:

           INSERT INTO `userfrosting`.`uf_authorize_group` (`id`, `group_id`, `hook`, `conditions`) VALUES (NULL, '3', 'uri_zerg', 'always()');