## Purpose

Retrieves an attribute by name. Allows you to search by character id, graphic id, or even no id at all.

## Usage

#### getAttribute(name, options)

* `name` is the name of the attribute.
* `options` allows for the following
  * `alert` - whether or not the GM should be warned if something goes wrong.
  * `characterid` - the id of the character sheet that contains the attribute. Defaults to `undefined`.
  * `graphicid` - the id of the graphic that represents a character. Defaults to `undefined`.
  * `setTo` -  the value you are writing to the attribute. Defaults to `undefined`.

Returns the attribute specified. If no attributes are found, the gm will be warned and it will return `undefined`. If multiple attributes are found, the gm will be warned and it will return the first attribute found.

If `setTo` is not `undefined` no warning will be given if the attribute does not exist. This is due to the fact that sometimes we will wish to create a new attribute only if it did not already exist. We do not need a warning when we are doing this.
