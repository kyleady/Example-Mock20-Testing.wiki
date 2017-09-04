## Purpose

Handles modifying attributes. It can set, add, subtract, multiply, and divide. The modifier can be the attribute's current value, max value, an inline, or a regular value. All of these changes are not saved. Instead, a modified attribute is returned.

## Usage

#### modifyValue(attribute, options)

* `attribute` - the attribute that will be modified.
* `options` - an object that allows for the following
  * `workingWith` - Designates if we are working with the current or max value of the attribute. Defaults to `'current'`.
  * `operator` - The type of operation that will be done. See NumberModifier.js. Defaults to `''`.
  * `sign` - The sign of the modifier. Defaults to `''`.
  * `modifier` - The modifier to apply to the attribute. Can be a string, number, `'max'`, `'current'`, or an inline indicator such as `'$[[0]]'`. Defaults to `''`.
  * `inlinerolls` - An array containing all the information on the inline rolls. Should be retrieved from `msg.inline`, where `msg` is from `on('chat:message', function(msg){});`. Defaults to `undefined`.

An object that contains a current and max property is returned.