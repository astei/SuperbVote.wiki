# Script Matcher

SuperbVote includes a `script` matcher that will run an arbitrary JavaScript file of your choice as a matcher. This is excellent for adding functionality SuperbVote doesn't include out of the box, such as integrating your own custom vote matching functionality.

Note that your script will be run asynchronously, and it will not be safe to access resources normally accessed in the main thread.

## Example matcher

### Service name is palindrome

```js
function matchVote(vote) {
    return palindrome(vote.serviceName);
}

function palindrome(word) {
    var cleaned = word.toLowerCase().replace(/[^a-z0-9]/g, "");
    return cleaned.split("").reverse().join("") == cleaned;
}
```

### Current player IP address is 127.0.0.1

**Note**: While this doesn't require `require-online: true`, it is highly recommended.

```js
var Bukkit = Java.type('org.bukkit.Bukkit')
var server = Bukkit.getServer()

function matchVote(vote) {
    var player = server.getPlayer(vote.uuid)
    if (player == null) return false
    return player.address.address.hostAddress === '127.0.0.1'
}
```

## API

`function matchVote(vote)` - called when SuperbVote receives a vote.

## Vote object

The `vote` object passed to `matchVote` can be manipulated like a regular JavaScript object.

* `String name`
* `UUID uuid` - **Java object**
* `String serviceName`
* `Date received` - **Java object**
* `boolean fakeVote` - Indicates /sv fakevote use
* `String worldName`