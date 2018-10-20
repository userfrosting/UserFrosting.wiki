<!-- --- title: Roadmap for UserFrosting 4.4 -->

**Main goals** : Up PHP version requirement, New secondary theme, replace CheckEnvironment & Tool for creating/updating language files

**Status**: Planning stage

**Related Milestone**: [4.4.0](https://github.com/userfrosting/UserFrosting/milestone/15)

# New user-facing features

 - Social login (#623)

# Miscellaneous
- Allow null group assignment for users
- Factor out password rehash from `User::onLogin` into `Hasher` class and create an interface for devs to implement their own legacy hash detection
- Switch over from Slim's `NotFoundException` to our own `UserFrosting\Support\Exception\NotFoundException`
- Factor out user creation logic from `AccountController`


# Client-side components

## Rewrite `ufForm` as a wrapper around jQuery Form Plugin?

This would outsource a significant amount of maintenance and feature development.  See https://github.com/jquery-form/form/blob/master/src/jquery.form.js.  Issues related to file uploading (#717) and filtering (#834) would be partially or completely solved by integrating this plugin.  Our extra features (validation, submit button locking, checkbox transformation) could still be part of our wrapper.