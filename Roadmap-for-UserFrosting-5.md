## Features

### CLI Tools

Start thinking about Bakery stubbing tools - create Sprinkle, create page

## Architecture

### Validation

Start thinking about using user-defined classes to supplement and eventually replace schema-based whitelisting/transformation/validation.

### Error-handling

Use UF's new `NotFoundException` instead of Slim's.  This removes dependencies on `Request` and `Response`.

## API changes

### Client-side

#### ufForm

- change `beforeSubmitCallback` to `beforeSubmit` ("callback" is redundant and smells of Hungarian notation)
