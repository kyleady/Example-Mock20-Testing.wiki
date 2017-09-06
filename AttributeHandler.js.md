## Purpose

This is an API Command that allows users to view and edit their attributes. However, I cannot know the attributes that you intend to use in your personal campaign. This API Command currently allows players to view/edit all of their characters attributes with no corrections for spelling, capitalization, or spacing.

## Usage

#### !attr [max] \<attribute name\> \<operator\> [\<modifier sign\>] [\<modifier absolute value\>]
  * `max` will optionally signal that we are working with the maximum of the attribute instead of its current value.
  * `attribute name` is the name of the attribute we are working with.
  * `operator` is the type of operation we are doing on the attribute. See [NumberModifier.js](https://github.com/kyleady/Example-Mock20-Testing/wiki/NumberModifier.js).
  * `modifier sign` is the optional sign of the modifier. `+` or `-`.
  * `modifier absolute value` is the positive value of the modifier. It may also be the words current or max.

Allows players to view and edit their attributes by making use of `attributeHandler()`.

## Examples

**!attr WS ?+ 10** would privately report the selected characters' Weapon Skill attribute +10 to the user without modifying the actual attribute.

**!attr Int /= 2** would divide the selected characters' Intelligence attribute by two and save the changes to the attribute.

**!attr max S = current** would set the selected characters' max Strength equal to their current values.

## Functions

#### attributeHandler(matches, msg, options)

* `matches` is an array of the matches delivered by [CentralInput.js](https://github.com/kyleady/Example-Mock20-Testing/wiki/CentralInput.js).
  * `matches[0]` is the same as `msg.content`, but is not used within this function.
  * `matches[1]` is whether or not the user is working with the max attribute `if matches[1] == 'max'`.
  * `matches[2]` is the exact name of the attribute.
  * `matches[3]` is the text operator (as determined by [NumberModifier.js](https://github.com/kyleady/Example-Mock20-Testing/wiki/NumberModifier.js)).
  * `matches[4]` is the sign of the modifier (optional).
  * `matches[5]` is the absolute value of the modifier. It may also be the word max or current. (optional).
* `msg` is the object that came from the event `on("chat:message", function(msg){});`
* `options` allows for the following
  * `options.show` - a flag for whether or not any results or alerts will be shown. By default this will be `true`.
  * `options.partyStat` - a flag for whether or not the attribute is a globally unique attribute that should be able to be accessed no matter what is selected. By default this will be `false`.
  * `option.bar` - the name of the token bar to use instead of the named attribute. Limited to `'bar1'`, `'bar2'`, and `'bar3'`. By default this will be `undefined`.

## Setup

Setup is not required for usage but does allow for for customization and ease of use for your personal Campaign.

#### makeAttributeHandlerRegex()
You can limit the attributes that players can access by using `makeAttributeHandlerRegex()`. If no array or string is given, `makeAttributeHandlerRegex()` will return a regex that will allow for any attribute. If an array or string is given, the regex will no longer require the API Command to begin with **attr** since it knows which attributes to watch for. Example: Use **!S += 1** instead of **!attr S += 1**.

````
var yourAttributes = ['WS', 'BS', 'S', 'T', 'Ag', 'Per', 'Wp', 'Int', 'Fel'];
var re = makeAttributeHandlerRegex(yourAttributes);
CentralInput.addCMD(re, function(matches, msg){
  statHandler(matches, msg);
}, true);

//this would recognize the following API Command: !Int += 10
````

#### correctAttributeName()

You can correct for spelling, capitalization, spacing, and alternate names within `function correctAttributeName(name)`.

````
function correctAttributeName(name){
  if(/^\s*(S|Str|Strength)\s*$/i.test(name)){
    name = 'S';
  }
  return name;
}

CentralInput.addCMD(re, function(matches, msg){
  matches[2] = correctAttributeName(matches[2]);
  statHandler(matches, msg);
}, true);
````
 

## Options

#### options.show

A flag for whether or not any results or alerts will be shown. By default this will be `true`.

````
//increased stats
matches[2] = 'WS';
matches[3] = '+=';
matches[5] = '10';
statHandler(matches, msg, {show: false});
matches[2] = 'S';
statHandler(matches, msg, {show: false});
matches[2] = 'T';
statHandler(matches, msg, {show: false});
matches[2] = 'Wp';
statHandler(matches, msg, {show: false});

//decreased stats
matches[2] = 'BS';
matches[3] = '-=';
matches[5] = '20';
statHandler(matches, msg, {show: false});
matches[2] = 'It';
statHandler(matches, msg, {show: false});
````

#### options.partyStat

A flag for whether or not the attribute is a globally unique attribute that should be able to be accessed no matter what is selected. By default this will be `false`.

````
var moneyRegex = makeStatHandlerRegex([
  'Shared Platinum',
  'Shared Gold',
  'Shared Silver',
  'Shared Copper'
]);

CentralInput.addCMD(moneyRegex, function(matches,msg){
  matches[2] = matches[2].trim();
  matches[2] = matches[2].replace(/\s+/, ' ');
  matches[2] = matches[2].toTitleCase();
  statHandler(matches,msg,{partyStat: true});
}, true);
````

#### options.bar

The name of the token bar to use instead of the named attribute. Limited to `'bar1'`, `'bar2'`, and `'bar3'`. By default this will be `undefined`.

````
var hpRegex = makeStatHandlerRegex('HP');
CentralInput.addCMD(hpRegex, function(matches,msg){
  matches[2] = 'HP';
  statHandler(matches,msg,{bar: 'bar3'});
}, true);
````

## Notes

`statHandler()` uses [EachCharacter.js](https://github.com/kyleady/Example-Mock20-Testing/wiki/EachCharacter.js), applying the API Command to each selected character or the player's default character.

`statHandler()` uses [AttributeValue.js](https://github.com/kyleady/Example-Mock20-Testing/wiki/AttributeValue.js), enabling local changes on generic characters.

If the operator contains a question mark, no edits will be made. The user will be privately informed of the attribute with the modifier.

If the operator contains an equals sign, the attribute will be modified. The user and the GM will be informed of the change. If `options.partyStat` is true, the change will be a public announcement.

If you attempt to set a local attribute in the graphic's gmnotes equal to its max value and there is no corresponding attribute on the character sheet, the temporary attribute will be deleted. This effectively resets the temporary attribute.

Note that players will not be alerted if the gm makes a change.