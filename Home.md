> **Wiki**

LGTM\* is a JavaScript library for object validation. LGTM provides a convenient,
expressive, and powerful builder syntax for declaring your validations. It
serves as the core of your application's validation logic, leaving concerns
about how and when to validate, how to display the results, and content
localization entirely in your hands. LGTM supports asynchronous operation with
promises and does its best to stay out of your way, letting you work the way you
want to.

## Resources

* [API Reference](wiki/API-Reference)
* [Interactive Demo](http://jsbin.com/edawidev/1/edit?js,output)
* [lgtm-js Google Group](https://groups.google.com/forum/#!forum/lgtm-js)
* [lgtm.js on Stack Overflow](http://stackoverflow.com/questions/tagged/lgtm.js)

## Installing

### Browser

Just copy the
[dist/lgtm-standalone.js](/square/lgtm/blob/master/dist/lgtm-standalone.js)
file into your project and load it as normal. The standalone version includes a
promise library ([RSVP.js](https://github.com/tildeio/rsvp.js)). If you want to
provide your own promise library, see the
[Configuration](wiki/Home#configuration) section below.

LGTM uses [browserify](http://browserify.org/), so LGTM will
register itself with any CommonJS or AMD setup you have. If it doesn't find
either of those it will export `LGTM` as a global with the module object.

You can also install it with bower:

```
$ bower install lgtm
```

LGTM should work in any modern browser, though it's been tested mostly in the
latest versions of Chrome, Safari, and Firefox.

### Node.js

```
$ npm install lgtm
$ node
> var LGTM = require('lgtm');
```


## Usage

LGTM can be used in either a browser or Node.js environment. These examples
will use the `LGTM` export from the main file as if it were a global in the
browser or you had done `var LGTM = require('lgtm');` in your Node.js files.

### Basic Validation

You need to make a validator and then tell it what attributes you want to
validate. You can use the `LGTM.validator()` function which returns a builder
to help you build a validator:

```js
var person = {
  firstName : 'Brian',
  lastName  : null,
  age       : 30
};

var lastNameRequired = true;

var validator =
  LGTM.validator()
    .validates('firstName')
      .required("You must enter a first name.")
    .validates('lastName')
      .when(function(){ return lastNameRequired; })
        .required("You must enter a last name.")
    .validates('age')
      .optional()
        .using(function(age){ return age > 18; }, "You must be over 18.")
    .build();
```

Once you have the validator you can use it on any object you want. All
validation is done asynchronously, which means that validation errors
may be returned in an unexpected order. Validation results are returned
via a promise:

```js
// Validate all attributes and return results with a promise.
validator.validate(person).then(function(result) {
  console.log(result); // { "valid": false, "errors": { "firstName": [ ], "lastName": ["You must enter a last name."], "age": [ ] } }
});
```

If you prefer the callback style, you can use that instead:

```js
validator.validate(person, function(err, result) {
  // ...
});
```

When using the callback style, LGTM follows the node.js convention of passing
any exception thrown or runtime error generated as the first argument. If there
is no exception then `err` will be `null`, even if the validated object turned
out to be invalid. When using the promise style runtime errors will be handled
as a rejected promise.

LGTM supports async using
[promises](http://blog.parse.com/2013/01/29/whats-so-great-about-javascript-promises/).
If the result of a validation function is a thenable (read: promise) then the
result of that validation will be whatever the promise resolves to. This could
allow you to check with your server for usernames being taken, for example:

```js
var validator =
  LGTM.validator()
    .validates('username')
      .using(function(username) {
        return $.getJSON('/check-username', { username: username })
                .then(function(response){ return !response.taken; });
      })
    .build();
```

### Multiple Validations Per Attribute

Each attribute may have multiple validations run by chaining them together:

```js
let validator =
  LGTM.validator()
    .validates('username')
      .required('Please enter a username')
      .using(username => !username || username[0] !== '$', 'Usernames may not start with "$")
    .build();
```

If you prefer, you can repeat the `validates` call to keep one validation
each:

```js
let validator =
  LGTM.validator()
    .validates('username')
      .required('Please enter a username')
    .validates('username')
      .using(username => !username || username[0] !== '$', 'Usernames may not start with "$")
    .build();
```

Note that in both cases both validations will run, even if the first one
fails. This may require that you guard against `null` or `undefined` values
as in the examples above.

### Custom Validations

If you find yourself using the same validations in several places you can
register your custom validation and use it just like the built-in `register()`
validation:

```js
LGTM.helpers.register('isEven', function(message) {
  this.using(function(value) { return value % 2 === 0; }, message);
});
```

Then just go ahead and use it just like any other validation helper:

```js
LGTM.validator()
  .validates('age')
    .isEven("You must have an even age!")
  .build();
```

To see more information about writing custom helpers see the [Custom
Helpers](wiki/Custom-Helpers) page.


### Multi-Attribute Validations

Sometimes an attribute value will be valid or not based on the value of some
other property on the object. In cases like that you can use the additional
arguments passed to validations to access more information about the object
being validated:

```js
// businesses only need street addresses if they're not mobile
LGTM.validator()
  .validates('street1')
    .using('street1', 'mobile', function(street1, mobile){ return street1 || mobile; }, "Please enter a street address.")
  .build();
```

The downside of this approach is that we're using `street1` as a substitute
for `required()`, though they aren't quite equivalent. Fortunately, we can
still use `required()` with a little bit of help from `when()`:

```js
// businesses only need street addresses if they're not mobile
LGTM.validator()
  .validates('street1')
    .when('mobile', function(mobile){ return !mobile; })
      .required("Please enter a street address.")
  .build();
```

For more information on these methods, see the API reference for
[`using()`](wiki/ValidatorBuilder#wiki-using) and
[`when()`](wiki/ValidatorBuilder#wiki-when).

### Configuration

If you already have a promise library in your application and don't want the
bundled one that comes with LGTM then you can configure LGTM to use it by
providing a `defer` function:

```js
// use LGTM with Q
LGTM.configure('defer', Q.defer);

// use LGTM with Ember's bundled RSVP
LGTM.configure('defer', Ember.RSVP.defer);
```

### Compatibility

Some JavaScript frameworks such as [Ember](http://emberjs.com/) use a method
for property access to support [computed
properties](http://emberjs.com/guides/object-model/computed-properties/). LGTM
supports the Ember approach and automatically calls `object.get(attr)` instead
of `object[attr]` to get the property value if `get()` is present on the object
being validated.

At this time LGTM does not have explicit integration with other libraries or
frameworks, but if you make an integration layer for a framework such as Ember,
Backbone, or Angular I'd be happy to list it here.


## Contributing

### Setup

First, install the development dependencies:

```
$ npm install
```

You may need to install the `grunt` command-line utility:

```
$ [sudo] npm install -g grunt-cli
```

Then, try running the tests:

```
$ grunt test
```

### Development

As you make changes you may find it useful to have everything automatically
compiled and ready to test interactively in the browser. You can do that using
the `develop` grunt task:

```
$ grunt develop
```

Then go to http://localhost:8000/ in your browser (run with `PORT={port}` to
override the default port).

### Pull Requests

1. Fork it
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create new Pull Request

Any contributors to the master lgtm repository must sign the [Individual
Contributor License Agreement (CLA)][cla].  It's a short form that covers our
bases and makes sure you're eligible to contribute.

[cla]: https://spreadsheets.google.com/spreadsheet/viewform?formkey=dDViT2xzUHAwRkI3X3k5Z0lQM091OGc6MQ&ndplr=1

When you have a change you'd like to see in the master repository, [send a pull
request](https://github.com/square/lgtm/pulls). Before we merge your request,
we'll make sure you're in the list of people who have signed a CLA.

\* LGTM is an initialism meaning *"looks good to me"*.
