## Purpose

When players intend to run an API Command they often forget to have their character selected. In that case it is useful to search for the one character they control and run the API Command on that character.

## Usage

#### defaultCharacter(playerid)

This function retrieves the one character object that is controlled by the player alone.
````
var character = defaultCharacter(playerid);
character.get('controlledby') == playerid;
````

If the player controls zero characters, the gm will be warned. `undefined` will be returned.

If the player controls more than one character, the gm will be warned. `undefined` will be returned. In the log a list of every character they control alone will be shown. Using that list you can trim away the characters you did not expect.

In the case where a player not only has their main character but also one or more loyal pets that they can control, I suggest making it so that both the player and the GM have control of the pets. Adding the GM changes nothing but having more than just one player controlling the pet makes `defaultCharacter()` ignore the pets.