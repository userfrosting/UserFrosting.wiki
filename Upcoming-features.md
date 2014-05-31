### These are features to be added in future releases.

## Authentication

* Add OAuth support, for users to create accounts and log in via Facebook/Google.
* Admin can allow users to log in via email address instead of username

## Security

* Deploy CSRF tokens on all forms and add "bulletproof sessions" as per http://blog.teamtreehouse.com/how-to-create-bulletproof-sessions.
* Admin control over session timeout

## Frontend Design

* Deploy the jqueryvalidator plugin for client-side validation (as opposed to our own, clunkier validator).
* Filter user list by name, group membership, etc.
* "Remember me" feature

## Language support

* Standardize all site messages using the `lang` function
* Add more languages

## Data management

* Full directory/subdirectory management tool for pages.
* Add ability for admins to add/remove user account fields, without having to modify code.

## Data flow

* Continue improving error-handling and rendering system.
* Auto-redirect to last visited page on login
