## Purpose

Before allowing a player to view and edit an attribute, it is sometimes necessary to check whether they would be able to view the character sheet holding the attribute. This is most often used when working with party attributes (see [AttributeHandler.js](https://github.com/kyleady/Example-Mock20-Testing/wiki/AttributeHandler.js)). They are attributes that are not on the player's character sheet, but rather some separate document.

## Usage

#### canViewAttr(name, options)
* `name` is the exact name of the Attribute
* `options` can contain the following
  * `alert` - whether or not the GM should be warned if something goes wrong. By default this is `true`.
  * `graphicid` - the id of the token which represents the character that holds the attribute you are trying to access. Defaults to `undefined`.
  * `characterid` - the id of the character that holds the attribute you are trying to access. Defaults to `undefined`.

The function will return the character's `'inplayerjournals'` split by each comma into an array.

If the character does not contain the attribute, `undefined` will be returned.

If no character is specified and multiple characters have the attribute, a warning will be sent to the GM and the first character found will be used.

If the character cannot be viewed by anyone, an array with an empty string will be returned: `['']`