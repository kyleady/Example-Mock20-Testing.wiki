## Purpose

A single function that can read and write character attributes. It can specify the character by character id, graphic id, or even not specify the character at all and search globally. If the graphic is a generic character and not a unique NPC, `attributeValue()` will attempt to read and write from the token itself first. This allows different enemies to keep track of their own attributes such as ammo, temporary strength bonuses, and higher intelligence despite the fact that they all use the same character sheet.

A generic character is identified by a token which leaves `'bar1_link'`, `'bar2_link'`, and `'bar3_link'` all unlinked yet still represents a character. If this is the case, `attributeValue()` reads from [LocalAttributes.js](https://github.com/kyleady/Example-Mock20-Testing/wiki/LocalAttributes.js) first. If the attribute is not found there, it will look in the character sheet. When writing, it will use [LocalAttributes](https://github.com/kyleady/Example-Mock20-Testing/wiki/LocalAttributes.js), leaving the character sheet untouched. This only applies to current values. Any attempt to read or write the max value of a generic character will be directed to the character sheet.

If you specify a graphicid that represents a character different from the characterid, it will default to the character that graphicid represents.


## Usage

#### attrValue(name, options)

* `name` is the exact name of the attribute you are attempting to access. The GM will be warned if that attribute does not exist.
* `options` allow for the following
  * `alert` - whether or not the GM should be warned if something goes wrong. Defaults to `true`.
  * `max` - whether or not we are working with the max value instead of the current value. Defaults to `false`.
  * `graphicid` - the id of the token which represents the character that holds the attribute you are trying to access. Defaults to `undefined`.
  * `characterid` - the id of the character that holds the attribute you are trying to access. Defaults to `undefined`.
  * `setTo` - the value you are writing to the attribute. Defaults to `undefined`.
  * `delete` - deletes the temporary attribute from the graphic. Defaults to `false`.
  * `bar` - the token bar to use instead of the named attribute. `options.bar` must be `'bar1'`, `'bar2'`, or `'bar3'`. Defaults to `undefined`.

## Examples

`attrValue('Profit Factor');` would return the current value of the only Profit Factor attribute in the Campaign. It does not matter where it is.

`attrValue('Insanity', {characterid: character.id, max: true});` would return the character's max Insanity.

`attrValue('Unnatural S', {graphicid: graphic.id, setTo: 2});` would set the Unnatural S of the character who represents the graphic to 2. The function will return the result of 2. Uses [LocalAttributes.js](https://github.com/kyleady/Example-Mock20-Testing/wiki/LocalAttributes.js) if the graphic is a generic character.

`attrValue('Wounds', {graphicid: graphic.id, bar: 'bar3'});` would return the current value of the graphic's third bar, even if it has nothing to do with Wounds.
