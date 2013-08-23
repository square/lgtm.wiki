### Helpers

Helpers are named shortcuts to common validations or conditions. See the list below for information on the built-in helpers or, if you don't see what you need, see the section below for writing custom helpers.

### Built-in Helpers

LGTM comes with some helpers you can use when building your validators.

<a name="core_required" href="#wiki-core_required">#</a> core.<b>required</b>(<i>message</i>)

Adds a validation for the current attribute that will fail if the value of the validated attribute is absent (i.e. `null`, `undefined`, or an all-whitespace string).

<a name="core_optional" href="#wiki-core_optional">#</a> core.<b>optional</b>()

Sets the condition for the current attribute's subsequent validations such that they will not be used unless the value to validate is present (i.e. not `null`, `undefined`, or an all-whitespace string).

<a name="core_email" href="#wiki-core_email">#</a> core.<b>email</b>(<i>message</i>)

Adds a validation for the current attribute that will fail if the value of the validated attribute is not an email address. This validation is meant to be a good default but may allow email addresses you don't want. Remember that you can always override any built-in helper (see [Custom Helpers](Helpers#custom-helpers)).

<a name="core_minLength" href="#wiki-core_minLength">#</a> core.<b>minLength</b>(<i>length</i>, <i>message</i>)

Adds a validation for the current attribute that will fail if the length of the value is less than the given `length`. This works for anything that has a `.length` property, such as strings and arrays.

<a name="core_maxLength" href="#wiki-core_maxLength">#</a> core.<b>maxLength</b>(<i>length</i>, <i>message</i>)

Adds a validation for the current attribute that will fail if the length of the value is greater than the given `length`. This works for anything that has a `.length` property, such as strings and arrays.

### Custom Helpers

The list above details the ones included with LGTM, but you can also add your own. Let's say you want a validation to check that a value is a URL:

```js
LGTM.helpers.register('url', function(message) {
  this.using(function(value) {
    return /^https?:/.test(value);
  }, message);
});
```

Now you can use your custom helper as a validation when building a validator:

```js
LGTM.validator()
  .validates('homepage')
    .url("Please enter a valid URL.")
  .build();
```

Obviously this validator is a bit naïve, but you can customize it to your needs. Let's look at a configurable validation:

```js
LGTM.helpers.register('between', function(min, max, message) {
  this.using(function(value) {
    return min <= value && value <= max;
  }, message);
});

LGTM.validator()
  .validates('rating')
    .between(1, 5, "Please rate between 1-5.")
  .build();
```

The basic validation function all validation helpers use is `using()`. You use `using()` yourself when building your validators for anything a built-in validation cannot express, which is probably often. You can make validations conditional by preceding the call to `using()` with a call to `when()`. Doing so will act as a condition for all subsequent validations for the same attribute. Let's break down one of the examples from the README:

```js
var validator =
  LGTM.validator()
    .validates('firstName')                               // set current attribute = firstName
      .required("You must enter a first name.")           // add validation for firstName
    .validates('lastName')                                // set current attribute = lastName
      .when(=> lastNameRequired)                          // conditionally run subsequent validations
        .required("You must enter a last name.")          // add (conditional) validation for lastName
    .validates('age')                                     // set current attribute = age
      .optional()                                         // conditionally run subsequent validations
        .using((age) => age > 18, "You must be over 18.") // add (conditional) validation for age
    .build();                                             // returns an object with validate() method
```
