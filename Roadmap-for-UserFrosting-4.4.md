<!-- --- title: Roadmap for UserFrosting 4.4 -->

**Main goals** : New translator, PHP 7.4 support and improved code quality

**Status**: Development started in `develop` branch

**Related Milestone**: [4.4.0](https://github.com/userfrosting/UserFrosting/milestone/15)

# Add support for PHP 7.4
 - [x] Add PHP 7.4 to Travis config
 - [ ] Enabled support for PHP 7.4 

# Rework locale and translator feature
 - [ ] Implement new locale metadata ([#850](https://github.com/userfrosting/UserFrosting/issues/850))
 - [ ] Add new locale selector for translator ([#868](https://github.com/userfrosting/UserFrosting/issues/868))
 - [ ] Load the correct `jquery-validation` locale. ([#755](https://github.com/userfrosting/UserFrosting/issues/755))
 - [ ] WELCOME message not in user's locale  ([#811](https://github.com/userfrosting/UserFrosting/issues/811))
 - [ ] Localisation of date and time in the activity tables ([#632](https://github.com/userfrosting/UserFrosting/issues/632))
 - [ ] Tool for creating/updating language files ([#671](https://github.com/userfrosting/UserFrosting/issues/671))

# Dependencies
- [ ] Replace `container-interop/container-interop` with `psr/container` as the first one is abandoned.

# Misc
- [ ] Refactor cache system ([#838](https://github.com/userfrosting/UserFrosting/issues/828))

# Other dev features
- [ ] Remove deprecated methods