### These are features to be added in future releases.

## General design

- [ ] Try implementing a Prolog-driven approach to access control rules
- [ ] Create templating system to generate forms and tables
- [ ] Overall abstractification of backend layers to make modifications less tedious
- [ ] Plugin system with menu templates

## Authentication

- [ ] Add OAuth support, for users to create accounts and log in via Facebook/Google.
- [x] Admin can allow users to log in via email address instead of username (added butterflyknife)

## Security

- [ ] Deploy CSRF tokens on all forms and add "bulletproof sessions" as per http://blog.teamtreehouse.com/how-to-create-bulletproof-sessions.
- [ ] Admin control over session timeout
- [x] Eliminate temporary passwords, use reset link instead

## Frontend Design
- [ ] Gravatar support (should be pretty easy, see https://en.gravatar.com/site/implement/images/php/)
- [ ] Add group description field.
- [ ] Switch over to the onvert all `.click()` items for dialogs into `.submit()` and add appropriate `form` elements.
- [ ] Allow user list page to filter user list by name, group membership, etc.  Paginate if user list becomes very long.
- [ ] "Remember me" feature
- [ ] Graph for new users/day, signins per day, etc
- [ ] Timezone support
- [ ] Deploy the bootstrapvalidator plugin (https://github.com/nghuuphuoc/bootstrapvalidator) for client-side validation (as opposed to our own, clunkier validator).

## Language support

- [ ] Standardize all site messages using the `lang` function
- [ ] Add more languages

## Data management

- [ ] Full directory/subdirectory management tool for pages.
- [ ] Add ability for admins to add/remove user account fields, without having to modify code.
- [ ] Add ability for admins to do a "password reset" on user accounts.
- [ ] Add ability for admins to enable/disable captcha.
- [ ] Add ability for admins to bulk add/remove users from groups.
- [ ] Add ability to easily copy auth rules from one group to another.
- [ ] Expand authorization feature to control other types of resources besides actions (e.g. links, templates, images, etc).
- [ ] Persistent DB connection?

## Data flow

- [ ] Consolidate server-side validation using Valitron (https://github.com/vlucas/valitron)
- [ ] Do we really need `account/index.php` since it just redirects to the user home page anyway?  Maybe we can forward users directly from `process_login.php`.
- [ ] Continue improving error-handling and rendering system.  Two types of errors: "immediate" and "after reload".  Do we still like the idea of having an "error stream" api (`user_alerts`)?
- [ ] Auto-redirect to last visited page on login

## Database structure

- [ ] Break user table into `users` and `user_events`?
- [ ] Make queries more generic so as to support other DB types (sqlLite, etc)

## Other ideas

- [ ] Server-side JS?
- [x] PM System - ( https://github.com/lilfade/UF-PMSystem )
- [ ] Profile management per user
- [ ] Online Users (shows logged in users navigating the site in the last X minutes)
- [ ] SMTP mail system