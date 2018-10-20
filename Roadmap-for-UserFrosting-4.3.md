<!-- --- title: Roadmap for UserFrosting 4.3 -->

**Main goals** : Locale fix and Getting up to date with dependencies versions.

**Status**: Planning stage

**Related Milestone**: [4.3.0](https://github.com/userfrosting/UserFrosting/milestone/18)

# Require at Least PHP 7.1 ([#908](https://github.com/userfrosting/UserFrosting/issues/908))
By the time 4.3 ships PHP5 will only be receiving security fixes. The same is true for PHP 7.0.x. Because of this, UserFrosting 4.3 will require at least PHP 7.1.

## Use stricter typing where possible
With PHP5 support removed, internally we should aim to leverage scalar type hints and strict typing as much as possible. This will continue work started in #711. The addition of type hints should not be added if they will cause significant backwards compatibility breaks. One of the goals of 4.3 is be a 'simple' upgrade from previous version. 

# Update Illuminate packages to their latest version ([#907](https://github.com/userfrosting/UserFrosting/issues/907))
Current version of UserFrosting is locked to Illuminate 5.4 because of a breaking change between Laravel 5.4 and 5.5. UserFrosting 4.3 will require the necessary fix to move to the latest version of Laravel.

# Update to FontAwesome 5 ([#870](https://github.com/userfrosting/UserFrosting/issues/870))

# Rework locale and translator feature
 - Implement new locale metadata ([#850](https://github.com/userfrosting/UserFrosting/issues/850))
 - Add new locale selector for translator ([#868](https://github.com/userfrosting/UserFrosting/issues/868))
 - Load the correct `jquery-validation` locale. ([#755](https://github.com/userfrosting/UserFrosting/issues/755))
 - WELCOME message not in user's locale  ([#811](https://github.com/userfrosting/UserFrosting/issues/811))
 - Localisation of date and time in the activity tables  ([#632](https://github.com/userfrosting/UserFrosting/issues/632))

# Upload profile picture/avatar ([#870](https://github.com/userfrosting/UserFrosting/issues/870))
Use the filesystem service introduced in 4.2 to enable this user user facing feature. Will also requires an update to Laravel, as the file download method was introduced in 5.5 and UF 4.2 still use Laravel 5.4

# Other dev features

 - Remove deprecated methods