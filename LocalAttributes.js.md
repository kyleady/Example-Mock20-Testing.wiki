## Purpose

Manages the storage and retrieval of attributes local to one graphic in that graphic's gmnotes.

## Usage

#### new LocalAttributes(graphic)

Creates a LocalAttributes object to manage a graphic's gmnotes. You can still write notes within your gmnotes. `LocalAttributes` will only view the content between the first `{` and the last `}`, it will ignore any other notes that may be written there.

````
var graphic = getObj('graphic', id);
var localAttrs = new LocalAttributes(graphic);

````

#### LocalAttributes.prototype.get(name)

Returns the value of the named local attribute. 

````
var localAttrs = new LocalAttributes(graphic);
log(localAttrs.get('Strength'));

````

#### LocalAttributes.prototype.set(name, newValue)

Stores a value for a local attribute in the graphic's gmnotes, whether or not the local attribute already exists. Calls `Localattributes.prototype.save()`.

````
var localAttrs = new LocalAttributes(graphic);
localAttrs.set('Strength', 19);

````

#### LocalAttributes.prototype.remove(name)

Deletes the named local attribute from the graphic's gmnotes. Calls `Localattributes.prototype.save()`.

````
var localAttrs = new LocalAttributes(graphic);
localAttrs.remove('Strength');

````

#### LocalAttributes.prototype.save()

Stores the LocalAttributes in the graphic's gmnotes. You can still write notes within your gmnotes. `LocalAttributes` will only edit the content between the first `{` and the last `}`, it will ignore any other notes that may be written there.

````
var localAttrs = new LocalAttributes(graphic);
localAttrs.save();

````