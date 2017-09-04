## Purpose

Creates an HTML Table to display an Attribute.

## Usage

#### attributeTable(name, attribute, options)

* `name` is the title of the table.
* `attribute` is an object that contains the following
  * `attribute.current` is the current value of the attribute.
  * `attribute.max` is the max value of the attribute.
* `options` is an object storing all the additional options for the function
  * `options.color` is the color used for the Max and Current labels. Defaults to `'00E518'`.