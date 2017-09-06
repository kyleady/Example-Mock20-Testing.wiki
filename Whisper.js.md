## Purpose

Regularly throughout this project I have the API warning the user of dangers, or the API simply informs the user what happened. This function is not only a central point to change the name of API but also a shorthand for whispering to a specific player who isn't the GM. By default, whisper will set `options.noarchive` to `true`, trimming out all these non-RP whispers.

## Usage

#### whisper(content, options)

* `content` is the string content of the whisper.
* `options` is the same as `options` from [sendChat()](https://wiki.roll20.net/API:Chat) with the following additional options
  * `speakingTo` is the id of the player we are whispering to or an array of ids. If any of the ids are `'all'`, it will send the message through [announce()](https://github.com/kyleady/Example-Mock20-Testing/wiki/Announce.js) instead. Defaults to whispering to the `'gm'`.
  * `speakingAs` is the same `speakingAs` from [sendChat()](https://wiki.roll20.net/API:Chat). Defaults to `'API'`.
  * `callback` is the same `callback` from [sendChat()](https://wiki.roll20.net/API:Chat). Defaults to `null`.
  * `gmEcho` will send the same whisper to the `'gm'` if `speakingTo` is not already whispering to a gm. Defaults to `false`.
  * `noarchive` is the same `options.noarchive` from [sendChat()](https://wiki.roll20.net/API:Chat) but it defaults to `true` here.

A common usage is whispering a result to a player and the gm.

## Examples
````
whisper('The result.', {speakingTo: msg.playerid, gmEcho: true});
````

Is the same as  

    sendChat('API', '/w \"' + getObj('player', msg.playerid).get('_displayname')
      + '\" The result.', null, {noarchive: true});
    if(!playerIsGM(msg.playerid)) {
      sendChat('API', '/w gm The result.', null, {noarchive: true});
    }
