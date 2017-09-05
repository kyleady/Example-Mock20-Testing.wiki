## Purpose

An ease of use function that allows you to quickly make an announcement through the API. Every input but the content of the announcement is optional, allowing the function to be concise. The announcement also defaults `options.noarchive` to `true` so that it does not clutter up your chat log.

## Usage

#### announce(content, options)

* `content` is the same as `content` from [sendChat()](https://wiki.roll20.net/API:Chat).
* `options` is the same as `options` from [sendChat()](https://wiki.roll20.net/API:Chat) with the following additional options
  * `options.speakingAs` allows you to set `speakingAs` from [sendChat()](https://wiki.roll20.net/API:Chat). It defaults to `'API'`.
  * `options.callback` allows you to set `callback` from [sendChat()](https://wiki.roll20.net/API:Chat).
  * `noarchive` is the same `options.noarchive` from [sendChat()](https://wiki.roll20.net/API:Chat), but it defaults to `true` instead.