## Features

### CLI Tools

Start thinking about Bakery stubbing tools - create Sprinkle, create page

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
