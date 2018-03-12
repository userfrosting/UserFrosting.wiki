**Main goals** : Manage sprinkles using Composer, introduce Vue.js support

**Status**: Planning stage

**Related Milestone**: [5.0](https://github.com/userfrosting/UserFrosting/milestone/14)

## Features

### Sprinkles management

- Automatic management of sprinkles with autogeneration of the sprinkle.json file and dependencies management ([#747](https://github.com/userfrosting/UserFrosting/issues/747))
- Adding vendor name to sprinkles ([#831](https://github.com/userfrosting/UserFrosting/issues/831))
- Factor our core, account and admin as independent sprinkles ([#830](https://github.com/userfrosting/UserFrosting/issues/830))

### CLI Tools
- Start thinking about Bakery stubbing tools - create Sprinkle, create page... ([#729](https://github.com/userfrosting/UserFrosting/issues/729) & [#728](https://github.com/userfrosting/UserFrosting/issues/728))

### Javascript frameworks

- Transition from Jquery/Handlebar to Vue.js
- Introduce Typescript support

## Architecture

### Validation

Start thinking about using user-defined classes to supplement and eventually replace schema-based whitelisting/transformation/validation.

### Authorization/Access Control

While storing permissions in the database is useful from a management/interface point of view, storing condition expressions in the database is probably not really necessary, and probably hurts performance because they need to be parsed, executed, and evaluated every time that permission is checked.  Seems like we could probably move the logic itself out of the database, and use a naming convention or explicit pointer to tell the authorization module where to find the logic for a particular permission.  See Laravel's [Authorization module](https://laravel.com/docs/5.5/authorization) for some ideas.

### Error-handling

Use UF's new `NotFoundException` instead of Slim's.  This removes dependencies on `Request` and `Response`.

## API changes

### Client-side

#### ufForm

- change `beforeSubmitCallback` to `beforeSubmit` ("callback" is redundant and smells of Hungarian notation)
